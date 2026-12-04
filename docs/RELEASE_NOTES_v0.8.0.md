# 🚀 Momentary v0.8.0 — General Release

> ### 🎉 Official v0.8.0 Stable Release
> **Momentary v0.8.0 is the official general release of the integration modernization.**
>
> This milestone introduces a dedicated web-based Visual Device Editor with live YAML previews and templates, one-click bidirectional webhook synchronization from Home Assistant, native Home Assistant entity and device registry reconciliation, automatic orphan pruning, executor-backed non-blocking atomic file I/O, and timezone-resilient state restoration.

---

## 🌟 Highlights & Key Features

### 1. Interactive Visual Device Editor & One-Click Webhook Sync
Easily manage and configure momentary switches through a modern card-based visual builder instead of manually writing YAML:
- **Hosted Cloud Builder:** Hosted on Google App Engine at **[https://momentary-dot-twrecked-tools.nn.r.appspot.com](https://momentary-dot-twrecked-tools.nn.r.appspot.com)** (and accessible via **[twrecked-tools](https://twrecked-tools.nn.r.appspot.com)**).
- **One-Click Sync via Home Assistant:** Navigate to **Settings -> Devices & Services -> Momentary** and click **Configure** on any group to launch the editor with existing switches preloaded. Clicking **Save & Return** securely delivers updated configurations to disk and reloads the integration via an authenticated webhook.
- **Hardware Preset Templates ("Quick Adds"):** One-click generation of common momentary patterns:
  - *Standard Push Button* (Pulse ON for 1s, revert to OFF)
  - *Garage Door Opener* (Pulse ON for 2s trigger)
  - *Staircase / Hallway Timer* (Hold ON for 60s with early cancel support)
  - *Normally-Closed Breaker Reset* (Normally ON, pulse OFF for 5s)
  - *Multi-Button Keypad* (Multiple momentary switches under a single device)
- **Local LAN Mode & Offline Support:** Run the editor locally via `python main.py` in `momentary-device-editor/` for full offline operation with zero external network traffic, or use the manual copy-paste / file download fallback.

### 2. Registry-First Identity Resolution & Clean Lifecycle Management
- **Native Home Assistant Registry Integration:** Entities and devices correlate directly with Home Assistant's `device_registry` and `entity_registry` via config entry IDs (`entry_id`).
- **Deterministic Unique IDs:**
  - Standalone switches: `switch.{dev_slug}` (or `switch.momentary_{dev_slug}` with prefix) with unique ID `{dev_slug}.momentary`.
  - Multi-entity devices: `switch.{switch_slug}` with unique ID `{dev_slug}_{switch_slug}.momentary`.
- **Automatic Orphan Pruning:** Removing a switch or device from your YAML configuration automatically unregisters and prunes the orphaned entity and device records from Home Assistant's registries upon integration reload.
- **Preserved Metadata on Reload:** Integration reloads retain registered unique IDs without resetting entities.

### 3. Asynchronous Core & State Hardening
- **Atomic Executor-Backed File I/O:** File reads and writes are safely executed off the main event loop via `hass.async_add_executor_job` using atomic temporary file swaps, eliminating event loop blocking.
- **Synchronous Event Callback:** Timer expiration is handled via a clean `@callback` on the active event loop, preventing event loop scheduling delays.
- **Race Condition & Timer Leak Prevention:** Rapidly re-triggering switches during an active countdown cancels running timer callbacks before rescheduling, preventing premature timeout cancellations.
- **Clean Entity Teardown:** Implemented `async_will_remove_from_hass` to cleanly cancel active timers when entities are removed, reloaded, or disabled.
- **Timezone-Safe State Restoration:** Stored `toggle_until` timestamps are safely parsed and normalized to UTC, preventing `TypeError` comparison crashes and missing attribute errors across Home Assistant restarts.

### 4. Compatibility & Modern Standards
- **Home Assistant 2026.7+ & Probatio Support:** Full compatibility with modern Home Assistant releases and the `probatio` schema validation engine, with graceful fallback to `voluptuous`.
- **Standardized Developer Tooling:** Reorganized repository utilities into `scripts/` (`scripts/install` and `scripts/publish-release`) and comprehensive system architecture documentation in [`docs/ARCHITECTURE.md`](ARCHITECTURE.md).

---

## ⚠️ Breaking Changes & Deprecations

While v0.8.0 preserves existing entity IDs and switch configurations without requiring manual changes, please review the following deprecations and behavioral updates:

1. **Minimum Home Assistant Version (`2026.7.0`)**:
   - Due to reliance on modern Home Assistant entity registry helpers, async device matching, and the `probatio` validation engine, Home Assistant **2026.7.0** or newer is required.

2. **Deprecation of Sidecar Storage (`momentary.meta.json`)**:
   - The `.storage/momentary.meta.json` storage file is now deprecated and is no longer written to.
   - Home Assistant's native entity and device registries are now the sole source of truth.
   - Existing unique IDs from previous versions are seamlessly recognized and preserved. Users can safely delete or ignore `.storage/momentary.meta.json`.

3. **Automatic Orphan Pruning on Reload**:
   - In previous versions, switches deleted from YAML could persist indefinitely in Home Assistant registries as ghost entities.
   - Starting in v0.8.0, any switch or device removed from your YAML configuration is automatically purged from the entity and device registries when the integration reloads.

4. **Removal of Undeclared `aiofiles` Dependency**:
   - The third-party dependency `aiofiles` has been completely eliminated in favor of Python standard library file handling dispatched via `hass.async_add_executor_job`.

---

## 📦 Upgrading to v0.8.0

- **HACS:** Update Momentary under **HACS -> Integrations**. Restart Home Assistant when prompted.
- **Manual:** Copy `custom_components/momentary/` into your `/config/custom_components/` directory and restart Home Assistant.
