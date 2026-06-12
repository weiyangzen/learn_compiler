# Research: sources/linux/drivers/hid/wacom_wac.c

## Purpose
This file contains the Wacom-specific HID parsing, input event reporting, input capability setup, battery/touch arbitration logic, LED/button handling, and product ID feature table for Wacom tablets, displays, remotes, wireless receivers, Bamboo pads, Intuos devices, Cintiqs, and HID-generic Wacom interfaces.

## Important APIs/Data Structures
The implementation revolves around `struct wacom_wac`, `struct wacom_features`, `struct wacom_shared`, and `struct hid_data` from `wacom_wac.h`. Public integration functions include `wacom_idleprox_timeout()`, `wacom_equivalent_usage()`, `wacom_wac_usage_mapping()`, `wacom_wac_event()`, `wacom_wac_report()`, `wacom_wac_irq()`, `wacom_setup_device_quirks()`, `wacom_setup_pen_input_capabilities()`, `wacom_setup_touch_input_capabilities()`, and `wacom_setup_pad_input_capabilities()`. Static helpers implement legacy packet decoders, HID-generic usage mapping/report finalization, battery notification, touch arbitration, numbered button and LED updates, and Bluetooth frame unpacking. The file also exports `wacom_ids[]` through `MODULE_DEVICE_TABLE(hid, wacom_ids)`.

## Control Flow
Raw non-HID-generic packets enter `wacom_wac_irq()`, which switches on `features.type` and dispatches to family-specific decoders such as PenPartner, PL/DTU/DTUS, Graphire, Intuos/Cintiq, Intuos Bluetooth, multitouch TabletPC, Bamboo/Intuos touch, Bamboo Pad, Wireless, and Remote handlers. Decoders parse bytes from `wacom_wac->data`, update shared proximity/touch/battery state, emit input events on pen/touch/pad devices, and request a final `input_sync()` when needed. HID-generic devices follow a different path: `wacom_wac_usage_mapping()` maps HID usages to input capabilities during setup, `wacom_wac_event()` records or emits each HID value, and `wacom_wac_report()` performs pre-report initialization, per-collection reporting, battery finalization, and pad sync.

## Dependencies
The file depends on the Linux HID subsystem, input subsystem including multitouch helpers, power supply updates through Wacom battery state, LED trigger helpers through Wacom LED objects, timers/work scheduling provided by the surrounding Wacom driver, unaligned endian helpers, jiffies, ktime, kfifo for remote status, and product/vendor constants. It includes `wacom.h`, so several called helpers and container structures are defined outside this listed file.

## Integration Points
Input integration is through `input_report_key()`, `input_report_abs()`, `input_report_rel()`, `input_mt_*()`, `input_event()`, `input_sync()`, and capability setup functions. HID integration is through report/usage mapping, report callbacks, `hid_hw_request()`, `hid_input_report()` rerouting for Bamboo Pad pen data, and the `wacom_ids` match table. Power integration is through battery notifications and delayed AES battery work. Workqueue integration occurs for battery, wireless, remote, and mode-change events. LED integration updates per-group selected LEDs when ExpressKeys or mode buttons are pressed.

## Risks
The file contains many protocol-specific byte offsets and product quirks, so regressions can be highly device-specific. Touch arbitration (`touch_arbitration`, `stylus_in_proximity`, and `touch_down`) affects both pen and touch streams and can suppress events if state is stale. HID-generic report handling has to group usages by collection and defer sync until report end; wrong field classification can create missing devices or duplicate events. Several compatibility behaviors are intentional, such as `ABS_MISC` tool IDs, mangled Intuos tool IDs, legacy wheel emulation, and udev/libwacom pad hints; removing them can break userspace.

## Test/Build Signals
Build signals are successful compilation with the surrounding Wacom HID driver and export of the HID device table. Runtime signals include matching known Wacom USB/Bluetooth/I2C/PCI IDs, correct creation of pen/touch/pad input devices with expected properties, clean packet parsing without unknown-report spam, valid multitouch slot sync, battery power-supply updates, remote status work scheduling, LED updates on pad buttons, and no idle-proximity timeout warnings during normal pen use.
