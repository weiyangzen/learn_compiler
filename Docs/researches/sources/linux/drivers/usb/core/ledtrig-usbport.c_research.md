# Research: sources/linux/drivers/usb/core/ledtrig-usbport.c

## Purpose

`ledtrig-usbport.c` implements the `usbport` LED trigger. When activated for an LED class device, it creates a sysfs `ports/` group containing one writable attribute per known USB hub port. Each attribute controls whether that port is observed. The LED turns on when at least one connected USB device is attached to an observed port, and turns off when no observed connected devices remain.

Device-tree `trigger-sources` can preselect observed ports for LEDs, allowing board descriptions to associate an LED with specific USB ports.

## Important APIs and Data Structures

- `struct usbport_trig_data` is per-LED trigger state:
  - `led_cdev`: active LED class device.
  - `ports`: list of tracked `usbport_trig_port` entries.
  - `nb`: USB notifier block.
  - `count`: number of currently connected USB devices under observed ports.
- `struct usbport_trig_port` represents one tracked hub port:
  - `data`: owning trigger state.
  - `hub`: USB hub device whose port is represented.
  - `portnum`: one-based port number.
  - `port_name`: sysfs attribute name like `<hub-name>-port<portnum>`.
  - `observed`: whether this port contributes to LED state.
  - `attr`: device attribute installed under the LED's `ports` group.
  - `list`: list linkage.
- LED trigger entry point is `usbport_led_trigger`, registered by `module_led_trigger()`, with `.activate = usbport_trig_activate` and `.deactivate = usbport_trig_deactivate`.
- USB event integration uses `usb_register_notify()` and `usb_unregister_notify()` with actions `USB_DEVICE_ADD` and `USB_DEVICE_REMOVE`.
- USB device enumeration over existing devices uses `usb_for_each_dev()`.

## Control Flow

Activation allocates `usbport_trig_data`, initializes the port list, creates the LED sysfs `ports` attribute group, iterates all existing USB devices, and for each device with `maxchild` creates one `usbport_trig_port` per child port through `usbport_trig_add_port()`. After initial port creation, `usbport_trig_update_count()` scans all USB devices and sets LED brightness to `LED_FULL` if any connected device is on an observed port. The trigger data is stored on the LED, and a USB notifier is registered.

Port creation allocates a `usbport_trig_port`, records the hub device and port number, determines the initial `observed` state via `usbport_trig_port_observed()`, constructs a sysfs attribute name, initializes show/store callbacks, and adds the attribute to the LED device's `ports` group. The attribute show path returns `0` or `1`; the store path accepts only `0`, `0\n`, `1`, or `1\n`, updates `observed`, and recalculates LED state.

Device-tree preselection in `usbport_trig_port_observed()` checks the LED node's `trigger-sources` phandles against the node returned by `usb_of_get_device_node(usb_dev, port1)`. If a matching phandle is found, the port starts observed. The code comments note that the node lookup is currently the connected device node, not a true port node.

USB add/remove notifications keep the dynamic port list and count current. On `USB_DEVICE_ADD`, the trigger adds child-port attributes for the new USB device if it is itself a hub, then increments `count` and turns the LED on if the added device is attached to an observed port. On `USB_DEVICE_REMOVE`, it removes any port attributes belonging to the removed hub and decrements `count`, turning the LED off when the last observed connected device disappears.

Deactivation removes all port attributes, removes the sysfs group, unregisters the USB notifier, and frees trigger data.

## Dependencies

The file depends on the LED class trigger framework, USB core device iteration and notifier APIs, sysfs/device attributes, Open Firmware helpers, and memory allocation/list utilities. Included headers are `<linux/device.h>`, `<linux/leds.h>`, `<linux/module.h>`, `<linux/of.h>`, `<linux/slab.h>`, `<linux/sysfs.h>`, `<linux/usb.h>`, and `<linux/usb/of.h>`.

It assumes `usb_device->parent`, `usb_device->portnum`, and `usb_device->maxchild` are maintained by the USB hub core, and that USB add/remove notifier payloads are `struct usb_device *`.

## Integration Points

- LED subsystem: exposes trigger name `usbport`; uses `led_set_trigger_data()`, `led_get_trigger_data()`, and `led_set_brightness()`.
- USB subsystem: scans current devices, observes USB add/remove notifications, and maps devices to parent hub/port tuples.
- Sysfs: creates a `ports` group under the LED device and dynamically adds/removes one file per hub port.
- Device tree: reads an LED node's `trigger-sources` phandles with `#trigger-source-cells` and compares them with USB device-node lookup results.
- Module metadata identifies the trigger and license for kernel module builds.

## Risks

- The `usbport_trig_port_show()` implementation returns `sysfs_emit(...) + 1`, which is unusual because `sysfs_emit()` already returns the number of bytes written. If intentional, it should be documented elsewhere; otherwise it risks reporting an incorrect read length.
- `usbport_trig_port_observed()` calls `of_node_put(port_np)` before later comparing `args.np == port_np`; using a released node pointer for comparison is fragile and may be a bug depending on OF node lifetime expectations.
- Count maintenance in the notifier is incremental, while manual sysfs changes force a full recount. If USB notifier ordering or observed-port matching changes, `count` can become inconsistent and LED state wrong.
- The trigger creates sysfs attribute names from hub device names. Name uniqueness depends on unique `dev_name(&usb_dev->dev)` values and stable hub naming.
- There is no explicit locking around the `ports` list and `count` in this file. Correctness depends on LED trigger sysfs operations and USB notifier callbacks not racing in a harmful way, or on external serialization not visible here.
- Adding ports for every USB device's `maxchild` means only hubs create attributes, but removal of a hub device also removes its attributes. Incorrect `maxchild` or notifier timing could leave stale attributes until deactivation.

## Test and Build Signals

- Build signals include successful compilation with LED trigger support and USB OF helpers available; module metadata should produce a `usbport` LED trigger.
- Activation should create an LED sysfs `ports/` group and files named after current hub ports.
- Writing `1` to one port file should turn the LED on when a USB device is connected to that hub/port; writing `0` should turn it off after recount if no other observed ports have devices.
- Hotplug tests should verify LED on/off transitions for `USB_DEVICE_ADD` and `USB_DEVICE_REMOVE`, including adding/removing a hub that contributes new port attributes.
- Device-tree tests should verify `trigger-sources` preselects the intended ports, while unmatched or absent OF data leaves ports unobserved by default.
