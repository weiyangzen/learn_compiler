# Research: sources/linux/drivers/usb/core/hub.h

## Purpose

`hub.h` is the private USB core hub header shared by hub implementation and nearby USB core code. It defines the kernel representations of a USB hub and a USB port, exposes hub/port helper prototypes, and provides small inline helpers for speed classification, port-power switching, power-good delay calculation, and debounce variants.

The header is intentionally structural: it centralizes the fields that `hub.c`, port-device code, PM paths, LED handling, Type-C integration, and other USB core modules need to coordinate hub state.

## Important APIs and Data Structures

- `struct usb_hub` represents a bound hub interface. Important fields include:
  - `intfdev`, `hdev`, `kref`: driver-model identity and lifetime.
  - `urb`, `buffer`, `status`, `status_mutex`: interrupt status polling and serialized status/control response storage.
  - `event_bits`, `change_bits`, `removed_bits`, `wakeup_bits`, `power_bits`, `child_usage_bits`, `warm_reset_bits`: per-port bitmaps for asynchronous hub event handling, logical changes, power state, runtime-PM usage, and USB3 warm reset recovery.
  - `descriptor`: hub class descriptor.
  - `tt`: transaction translator state for FS/LS devices behind high-speed hubs.
  - `mA_per_port`, PM descendant wake count, and flags such as `limited_power`, `quiescing`, `disconnected`, `in_reset`, and quirk flags.
  - LED/initialization work items, IRQ URB retry timer, `ports` array, and `onboard_devs` list.
- `struct usb_port` represents one physical or logical downstream port. Important fields include:
  - `child`: attached USB device.
  - `dev`: port device in the driver model.
  - `port_owner`: usbfs/user claim owner.
  - `peer`: paired USB2/USB3 port for the same connector.
  - `connector`: Type-C connector handle.
  - PM/QoS, connection type, state mirror, sysfs state node, location, status mutex, over-current counter, port number, quirks, early-stop/ignore-event flags, SuperSpeed flag, and U1/U2 LPM permit flags.
- `to_usb_port()` converts a `struct device *` to `struct usb_port *`.
- Prototypes expose hub creation/removal of port devices, port power, hub lookup, hub refcounting, port debounce/status/control helpers, and port-power status testing.
- Inline helpers:
  - `hub_is_port_power_switchable()`
  - `hub_is_superspeed()`
  - `hub_is_superspeedplus()`
  - `hub_power_on_good_delay()`
  - `hub_port_debounce_be_connected()`
  - `hub_port_debounce_be_stable()`

## Control Flow

The header itself has no runtime control flow, but it defines the state layout that `hub.c` uses throughout hub lifecycle handling:

1. `hub_probe()` allocates `struct usb_hub`, initializes work/timer/refcount members, and stores it as interface data.
2. `hub_configure()` fills `descriptor`, allocates status buffers and `ports`, creates one `struct usb_port` per downstream port, initializes power and TT metadata, and submits hub activation work.
3. Interrupt URB completion and `hub_event()` communicate via the hub bitmaps in this header.
4. Port event handling uses each `struct usb_port` to find child devices, serialize suspend/resume vs event handling through `status_lock`, track over-current, enforce ownership, and update sysfs-visible state.
5. Disconnect, reset, suspend, resume, and Type-C attach/detach paths update these same hub and port fields before freeing them in `hub_disconnect()`.

## Dependencies

`hub.h` includes `<linux/usb.h>`, `<linux/usb/ch11.h>`, `<linux/usb/hcd.h>`, `<linux/usb/typec.h>`, and local `"usb.h"`. As a result, it depends on USB descriptor/status definitions, HCD structures, Type-C connector types, USB device state types, PM QoS request types, kernfs nodes, workqueue/timer/list primitives indirectly available through the included kernel headers, and USB core-private definitions.

The `USB_MAXCHILDREN` compile-time check ensures that the one-word bitmap arrays remain large enough for supported port counts. This assumes no supported build configuration has more than 31 children, leaving bit zero for hub status and bits one through N for ports.

## Integration Points

- `hub.c` is the primary consumer and producer of almost every field.
- Port device management code uses `struct usb_port`, `to_usb_port()`, and `usb_hub_create_port_device()`/`usb_hub_remove_port_device()`.
- Runtime PM and sysfs code observe `usb_port.state`, `state_kn`, `child_usage_bits`, and `status_lock`.
- Type-C support uses `usb_port.connector`, `peer`, `connect_type`, and location metadata.
- HCDs and USB core users call exported helpers declared here for port status, power, debounce, and hub lookup.
- LED support uses `has_indicators`, `indicator[]`, and `leds`.
- Transaction translator support uses the embedded `struct usb_tt`.

## Risks

- The hub and port structures encode many cross-subsystem ownership rules. Field changes can silently break ABI-like assumptions within USB core even though the header is private.
- Bitmap sizing is intentionally fixed at one `unsigned long`; increasing `USB_MAXCHILDREN` or changing bit numbering requires revisiting all bitmap users.
- `hub_is_port_power_switchable()` assumes `hub->descriptor` is valid when `hub` is non-NULL, so callers must not use it before descriptor allocation/configuration or after teardown.
- State mirroring between `usb_device->state` and `usb_port.state` depends on `device_state_lock` and sysfs notification in `hub.c`; direct writes outside the intended helpers can make userspace-visible state stale.
- `struct usb_port.child`, `port_owner`, and peer/connector fields are shared across hotplug, PM, and user ownership paths; lock discipline comes from the implementation, not from the header.

## Test and Build Signals

- Compile signals include successful inclusion from `hub.c` and other USB core files, no structure field mismatches, and no `event_bits[] is too short!` preprocessor failure.
- PM-enabled builds should exercise fields guarded by `CONFIG_PM`, especially `wakeup_enabled_descendants`.
- Runtime signals are indirect: port devices should appear under hubs, sysfs state should update on attach/detach/suspend, Type-C attach/detach should receive the correct connector, hub LEDs should work on indicator-capable hubs, and per-port power/status helpers should report expected states.
