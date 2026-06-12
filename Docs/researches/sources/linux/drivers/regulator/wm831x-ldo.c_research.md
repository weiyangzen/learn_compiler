# Research: sources/linux/drivers/regulator/wm831x-ldo.c

## Purpose
This file implements WM831x LDO regulator support for general-purpose LDOs, analogue LDOs, and alive LDOs. It registers separate platform drivers for these hardware classes and maps voltage, mode, bypass, suspend-voltage, and fault behavior into regulator APIs.

## Important APIs and Data Structures
- `struct wm831x_ldo` stores generated names, supply names, descriptor, base register, parent WM831x pointer, and registered regulator.
- `wm831x_gp_ldo_ops`, `wm831x_aldo_ops`, and `wm831x_alive_ldo_ops` define the three operation families.
- `wm831x_gp_ldo_ranges` and `wm831x_aldo_ranges` describe distinct 32-selector voltage ranges.
- `wm831x_ldo_uv_irq()` converts LDO undervoltage IRQs into regulator notifier events.
- Mode helpers translate WM831x register bits into regulator normal, idle, and standby modes.

## Control Flow
General-purpose and analogue LDO probe paths derive IDs, map register resources, generate regulator and supply names, fill descriptors with voltage ranges and regmap fields, register regulators, request UV IRQs, and store state. Alive LDO probe is similar but uses a smaller linear selector range, no UV IRQ path, and a fixed enable time.

Runtime status reads the LDO status register first and then the undervoltage status register for GP/analogue LDOs. GP LDO mode uses both control and ON registers to distinguish normal, idle, and standby. Analogue LDO mode only toggles the ON mode bit between normal and idle.

## Dependencies
- WM831x MFD core, regmap, IRQ translation, platform data, and register definitions.
- Regulator framework regmap helpers for voltage, enable, bypass, and status mapping.
- Platform resources for per-LDO register bases and UV IRQ names.

## Integration Points
- Platform driver names are `wm831x-ldo`, `wm831x-aldo`, and `wm831x-alive-ldo`.
- Supply names are generated as `LDO%dVDD`.
- Platform data provides per-LDO regulator init data.
- UV faults reach consumers as `REGULATOR_EVENT_UNDER_VOLTAGE`.

## Risks
- ID derivation depends on parent numbering and platform IDs; mismatches can bind constraints to the wrong LDO.
- `wm831x_aldo_get_mode()` returns 0 on register-read failure instead of a negative error, which can mask read failures.
- Mode semantics differ by LDO family and can be confused with status semantics.
- The module alias for alive LDO uses `wm831x-aliveldo`, while the driver name contains `wm831x-alive-ldo`.

## Test and Build Signals
- Build requires WM831x MFD and regulator support.
- Probe tests should cover all three LDO platform driver names and missing resource/IRQ failure paths.
- Runtime tests should verify GP LDO normal/idle/standby modes, analogue normal/idle mode, bypass, suspend voltage, and alive LDO enable timing.
- Fault tests should confirm UV IRQs notify consumers for GP and analogue LDOs.
