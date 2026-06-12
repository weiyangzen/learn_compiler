# Research: sources/linux/net/bluetooth/leds.c

## Purpose

`leds.c` connects Bluetooth HCI device power state to the Linux LED trigger framework when `CONFIG_BT_LEDS` is enabled. It provides one global trigger for aggregate Bluetooth power and per-HCI-device triggers named from the device name.

The file lets LEDs reflect whether a specific controller is powered and whether any Bluetooth controller in the system is currently up.

## Important APIs/Data Structures

- `DEFINE_LED_TRIGGER(bt_power_led_trigger)` defines the global `bluetooth-power` trigger storage.
- `struct hci_basic_led_trigger` wraps a `struct led_trigger` with the owning `struct hci_dev *hdev`.
- `to_hci_basic_led_trigger()` converts from the embedded `led_trigger` back to `struct hci_basic_led_trigger`.
- `hci_leds_update_powered(struct hci_dev *hdev, bool enabled)` updates both the per-device power trigger and the global Bluetooth power trigger.
- `power_activate(struct led_classdev *led_cdev)` initializes a newly attached LED's brightness from the current `HCI_UP` bit of the associated HCI device.
- `led_allocate_basic()` allocates, names, and devm-registers a per-device LED trigger.
- `hci_leds_init(struct hci_dev *hdev)` creates the per-device `hdev->power_led` trigger.
- `bt_leds_init()` and `bt_leds_cleanup()` register and unregister the global simple trigger.

## Control Flow

Global initialization calls `bt_leds_init()`, which registers the simple trigger named `bluetooth-power` and stores it in `bt_power_led_trigger`. Cleanup calls `bt_leds_cleanup()` to unregister it.

Per-device initialization calls `hci_leds_init()`. That delegates to `led_allocate_basic()` with the `"power"` suffix. The helper allocates `struct hci_basic_led_trigger` with device-managed memory, records the HCI device pointer, assigns the activate callback, constructs a trigger name in the form `<hdev->name>-power`, and registers the trigger with `devm_led_trigger_register()`. On failure it frees the allocated name and trigger wrapper.

When an HCI device power state changes, `hci_leds_update_powered()` first updates that device's `hdev->power_led` trigger to `LED_FULL` or `LED_OFF` if the per-device trigger exists. If the reported state is off, it scans `hci_dev_list` under `hci_dev_list_lock`; if any other HCI device still has `HCI_UP` set, the aggregate state is forced back to on. Finally, it updates the global Bluetooth trigger to reflect whether at least one controller is powered.

When an LED class device attaches to a per-HCI trigger, `power_activate()` retrieves the owning HCI device through the trigger wrapper and sets initial brightness based on whether `HCI_UP` is currently set.

## Dependencies

- `<net/bluetooth/bluetooth.h>` supplies Bluetooth logging and common Bluetooth definitions.
- `<net/bluetooth/hci_core.h>` supplies `struct hci_dev`, `hci_dev_list`, `hci_dev_list_lock`, device flags, and the `HCI_UP` bit.
- `"leds.h"` provides the declarations and `CONFIG_BT_LEDS`-gated interface.
- The Linux LED trigger framework supplies `struct led_trigger`, `DEFINE_LED_TRIGGER`, `led_trigger_event()`, `led_set_brightness()`, `led_trigger_register_simple()`, `led_trigger_unregister_simple()`, and devm LED trigger registration.
- Device-managed allocation helpers (`devm_kzalloc()`, `devm_kasprintf()`, `devm_kfree()`) bind per-device trigger lifetime to the HCI device.

## Integration Points

- HCI device setup calls `hci_leds_init()` so each controller can expose a `<hdev>-power` LED trigger.
- HCI power transitions call `hci_leds_update_powered()` to keep both per-device and global Bluetooth LEDs synchronized with controller state.
- Bluetooth subsystem initialization and cleanup call `bt_leds_init()` and `bt_leds_cleanup()` for the global aggregate trigger.
- LED class devices can bind to either the global `bluetooth-power` trigger or a specific controller's `<name>-power` trigger.
- The aggregate trigger integrates with the shared `hci_dev_list`, so it remains on while any registered controller is up.

## Risks

- The aggregate update scans all HCI devices only when the current device is being disabled. Missed calls to `hci_leds_update_powered()` on state transitions can leave the global LED stale.
- Per-device trigger names depend on `hdev->name`; name instability or duplicate HCI names would affect LED trigger naming.
- `hci_leds_update_powered()` assumes `hci_dev_list_lock` protects iteration over `hci_dev_list`; changes to HCI device list locking must keep this reader synchronized.
- `led_allocate_basic()` manually frees devm allocations on registration failure. Changes should avoid double-freeing device-managed memory or leaking the generated trigger name.
- `bt_power_led_trigger` can be `NULL` before global registration or after cleanup, so callers must remain sequenced by Bluetooth subsystem initialization and teardown.

## Test/Build Signals

- The file is compiled only when `CONFIG_BT_LEDS` enables the declarations in `leds.h`; otherwise callers get inline no-op functions.
- Build coverage should include both `CONFIG_BT_LEDS=y/m` and disabled configurations to catch missing LED-framework includes or declaration mismatches.
- Runtime validation can bind an LED to `bluetooth-power`, bring one HCI device up and down, and confirm the trigger stays on while any controller remains `HCI_UP`.
- Per-device validation can bind an LED to `<hdev->name>-power` and confirm activation initializes brightness to the current controller state.
- Error-path validation should exercise allocation or registration failure in `led_allocate_basic()` and confirm `hdev->power_led` remains `NULL`.
