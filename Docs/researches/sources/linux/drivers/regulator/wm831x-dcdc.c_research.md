# Research: sources/linux/drivers/regulator/wm831x-dcdc.c

## Purpose
This file implements WM831x DC-DC style regulators: voltage bucks, power bucks, boost converters, and external power-enable outputs. It registers multiple platform drivers because the WM831x MFD exposes these hardware blocks as separate child device types.

## Important APIs and Data Structures
- `struct wm831x_dcdc` stores per-regulator names, descriptor, base register, parent WM831x pointer, registered regulator, optional DVS GPIO, and cached ON/DVS selectors.
- `wm831x_buckv_ops`, `wm831x_buckp_ops`, `wm831x_boostp_ops`, and `wm831x_epe_ops` describe the four operation families.
- `wm831x_buckv_ranges` models BUCKV voltage selection with a fixed low range and 12.5 mV stepped range.
- `wm831x_dcdc_get_status()` reports off, on, or error using DCDC status, undervoltage, overvoltage, and high-current registers.
- IRQ handlers convert undervoltage and overcurrent faults into regulator notifier events.

## Control Flow
BUCKV probe derives an ID from platform numbering, maps the register resource, builds names and supply names, reads cached ON and DVS selectors, optionally initializes DVS GPIO control from platform data, registers the descriptor, and requests UV and high-current IRQs.

BUCKV voltage setting prefers switching an existing ON or DVS selector through the GPIO when possible. Otherwise it writes the ON selector, optionally toggles DVS low, and updates the DVS selector when the new voltage is higher. BUCKP uses simpler regmap selector operations and a suspend-voltage writer. Boost and EPE registration provide enable/status only.

The module registers four platform drivers together with `platform_register_drivers()` at subsystem init.

## Dependencies
- Parent WM831x MFD core, regmap, IRQ translation, platform data, and register definitions.
- Optional DVS GPIO and `struct wm831x_buckv_pdata`.
- Regulator framework regmap helpers and notifier chain.
- Platform resources for register bases and named IRQs.

## Integration Points
- Platform driver names are `wm831x-buckv`, `wm831x-buckp`, `wm831x-boostp`, and `wm831x-epe`.
- Supply names are generated as `DC%dVDD` for DCDC regulators.
- Fault IRQs notify regulator consumers of undervoltage and overcurrent events.
- Platform data supplies per-regulator init data and DVS behavior.

## Risks
- DVS GPIO setup logs errors but allows operation to continue, so performance behavior can silently fall back.
- ID derivation depends on `wm831x_num` and platform-device IDs; inconsistent MFD numbering can bind pdata to the wrong rail.
- BUCKV caches selector state locally, so any external register changes can desynchronize get/set behavior.
- Boost and EPE regulators expose limited control and rely on shared DCDC status bits.

## Test and Build Signals
- Build requires WM831x MFD, GPIO descriptors, platform devices, and regulator support.
- Probe tests should cover all four platform driver types and missing resource/IRQ paths.
- Runtime tests should validate BUCKV DVS selector switching with and without a GPIO.
- Fault-injection tests should verify UV and HC IRQs produce regulator notifier events.
