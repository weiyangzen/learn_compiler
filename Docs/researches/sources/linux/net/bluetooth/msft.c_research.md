# Research: sources/linux/net/bluetooth/msft.c

## Purpose
`msft.c` implements Microsoft Bluetooth vendor extension support, focused on reading vendor features, offloading LE advertisement monitors, managing address-filter assist behavior, handling MSFT vendor events, and coordinating suspend/resume cleanup.

## Important APIs/Data Structures
- Vendor command payloads include read-supported-features, LE monitor advertisement, cancel monitor advertisement, and advertisement filter enable structures.
- `struct msft_data` stores supported feature bits, vendor event prefix, monitor handle mappings, address filters, suspend/resume flags, filter-enable state, and `filter_lock`.
- `struct msft_monitor_advertisement_handle_data` maps mgmt monitor handles to controller MSFT handles and remembers RSSI/filter parameters.
- `struct msft_monitor_addr_filter_data` tracks dynamically created address filters with `AF_STATE_IDLE`, `AF_STATE_ADDING`, `AF_STATE_ADDED`, and `AF_STATE_REMOVING`.
- Public functions include `msft_register()`, `msft_release()`, `msft_do_open()`, `msft_do_close()`, `msft_vendor_evt()`, `msft_add_monitor_pattern()`, `msft_remove_monitor()`, `msft_set_filter_enable()`, `msft_suspend_sync()`, `msft_resume_sync()`, `msft_get_features()`, and `msft_curve_validity()`.

## Control Flow
Registration allocates `msft_data` and initializes lists/locks. On controller open, `msft_do_open()` reads supported features using the controller vendor opcode, stores feature bits and optional event prefix, enables advertisement filtering when supported, and re-registers existing monitors. Adding a monitor validates RSSI thresholds, packs pattern data into a vendor command, sends it synchronously, and records the controller handle returned by firmware. Removing a monitor sends cancel, removes handle mappings, optionally frees the mgmt monitor, and tears down address filters. Vendor events are prefix-filtered, decoded by event code, and the LE monitor-device event updates `hdev->monitored_devices` or creates/cancels address filters depending on the `HCI_QUIRK_USE_MSFT_EXT_ADDRESS_FILTER` quirk.

## Dependencies
The file depends on HCI synchronous command helpers, mgmt advertisement monitor types, `mgmt_adv_monitor_device_lost()`, HCI device locking, idr iteration over `hdev->adv_monitors_idr`, and `mgmt_util.h` only indirectly for shared mgmt context. It is compiled only when wired by `CONFIG_BT_MSFTEXT` through `msft.h` and the Bluetooth build.

## Integration Points
The HCI core calls registration/open/close/release hooks as controllers are created and powered. Advertisement monitor management uses these functions to offload monitor patterns when the vendor feature bit is present. HCI vendor event dispatch calls `msft_vendor_evt()` with controller-specific event payloads. Suspend/resume paths call the synchronous remove/re-register helpers.

## Risks
Lock ordering is delicate: some helpers require `hdev->lock`, others require `hci_req_sync_lock`, and address-filter operations require `filter_lock`. Address filters can be queued for asynchronous sync commands while vendor events are arriving, so state transitions must prevent duplicate filters and use-after-free. This snapshot contains visible suspicious duplicated lines, including a repeated `bacmp()` condition, duplicated `return -EINVAL`, and duplicated `cp->rssi_low` assignment; those are high-value build/review signals. Error handling in `msft_set_filter_enable()` returns 0 even when the sync command fails, relying on state callback handling rather than propagating failure.

## Test/Build Signals
Build with `CONFIG_BT_MSFTEXT=y` should catch syntax issues. Runtime validation needs vendor-extension-capable controller tests for feature discovery, event-prefix matching, add/remove monitor commands, suspend/resume re-registration, device-found/lost mgmt notifications, and the address-filter quirk path.
