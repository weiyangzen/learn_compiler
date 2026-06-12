# Research: sources/linux/drivers/extcon/extcon-rtk-type-c.c

## Purpose
This file implements a Realtek platform Type-C/extcon driver. It programs SoC Type-C CC detection registers, alternates between host and device detection modes, publishes USB/USB-host extcon state with Type-C properties, optionally registers a Type-C class port, applies SoC-specific CC calibration parameters from static tables and nvmem, and exposes debugfs status.

## Important APIs/Data Structures
- `struct cc_param` holds CC resistor code and voltage-reference calibration fields.
- `struct type_c_cfg` is per-SoC configuration: parameter version, DFP current mode, CC1/CC2 defaults, debounce, and whether to use hardware defaults.
- `struct type_c_data` is live device state: MMIO base, extcon, IRQ, optional Kylin RD GPIO, computed CC parameters, attach/detach state, CC status snapshots, spinlock, delayed work, debugfs root, and Type-C port.
- Register macros define offsets for CC controls, status, debounce/interrupt control, and DBUS power control.
- `switch_type_c_dr_mode()` is the central extcon/Type-C role notifier.
- `host_device_switch()` is the delayed state-machine worker that alternates detection and processes connection changes.

## Control Flow
Probe maps MMIO, parses the IRQ, requests the shared interrupt, initializes the spinlock, optionally obtains a Kylin RD-control GPIO, copies OF match-data configuration, adjusts parameters through nvmem calibration, initializes delayed work, initializes hardware detection, stores drvdata, registers the extcon device, and creates debugfs files.

Initialization writes computed CC code/vref/debounce values, starts in device-detection mode, calls `detect_host()`, schedules immediate delayed work, and registers a Type-C port from a `connector` child node if one is not already present. Extcon registration advertises VBUS, Type-C polarity, and SuperSpeed properties for both USB and USB-host.

Detection alternates between DFP and UFP mode with `host_device_switch_detection()`. `detect_type_c_state()` reads interrupt and CC status under the spinlock and classifies host/device attach or detach on CC1/CC2, with long software debounce delays for capacitive effects and a short debounce for some PD adapters. When a change is found, `host_device_switch()` calls `connector_attached()` or `connector_detached()`, which updates extcon, Type-C class roles, CC plug routing, interrupt enable state, and future detection scheduling.

The IRQ handler calls the same state detector, clears interrupt status when a connection change is observed, and schedules the worker immediately. Suspend prepare and remove cancel work, disable interrupts/CC detection, and reset CC control registers; resume reinitializes the hardware state machine.

## Dependencies
- Platform device, OF match data, MMIO, IRQ, GPIO descriptor, nvmem, debugfs, SoC matching, extcon provider, USB OTG role constants, and Type-C class APIs.
- Firmware must provide compatible strings matching one of the Realtek SoC config tables and a `connector` child with `power-role` and `data-role`.
- Optional nvmem cells `usb-cal` or `usb-type-c-cal` supply calibration overrides depending on SoC family.

## Integration Points
- Binds as platform driver `extcon-rtk-type_c` with compatibles for RTD1295, RTD1312C, RTD1315E, RTD1319, RTD1319D, RTD1395, RTD1619, and RTD1619B.
- Publishes `EXTCON_USB` and `EXTCON_USB_HOST` with VBUS, polarity, and SuperSpeed properties.
- Registers a Type-C port and implements `.dr_set` to let Type-C consumers force host/device/none data roles.
- Uses `usb_debug_root` to expose `type_c/parameter` and `type_c/status` debugfs files when debugfs is enabled.
- Uses `soc_device_match()` for Kylin-specific plug switching and RD-control GPIO handling.

## Risks
- Several MMIO writes in `extcon_rtk_type_c_init()` compute values but do not visibly write every updated value back, making register programming order fragile.
- The state machine uses `mdelay(300)` in interrupt context for some debounce paths, which can cause long IRQ latency.
- Probe registers the Type-C port during `extcon_rtk_type_c_init()` before extcon registration; early role updates need `edev` to be valid only after registration.
- Error paths after `devm_request_irq()` call `free_irq()` in remove even though the IRQ was requested with devm, which can create ownership/lifetime surprises.
- The field name `use_defalut_parameter` is misspelled but consistently used; external readers may miss it.
- Nvmem parsing assumes buffer sizes sufficient for indexed bytes and does not validate `buf_size` before reading.
- `setup_type_c_parameter()` updates the copied match-data calibration in place, so repeated init paths must not reapply additive calibration unexpectedly.

## Test/Build Signals
- Build requires extcon, Type-C class, nvmem consumer, debugfs optional support, SoC device matching, and Realtek platform headers available in the kernel tree.
- Runtime signals include successful MMIO map, IRQ mapping/request, match-data copy, parameter setup, Type-C port registration, extcon registration, and immediate worker-driven initial state.
- Tests should cover each supported compatible's parameter table, v0/v1 nvmem calibration paths, Kylin RD GPIO path, host attach/detach on CC1/CC2, device attach/detach on CC1/CC2, manual Type-C role changes through `.dr_set`, suspend/resume reinitialization, remove cleanup, and debugfs output consistency.
