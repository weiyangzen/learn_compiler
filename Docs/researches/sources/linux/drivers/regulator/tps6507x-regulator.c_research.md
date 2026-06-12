# Research: sources/linux/drivers/regulator/tps6507x-regulator.c

## Purpose
This file implements the regulator child driver for TPS6507x/TPS65073 PMICs. It exposes three DCDC rails and two LDO rails through the regulator framework using parent MFD read/write callbacks rather than regmap helpers.

## Important APIs and Data Structures
- `struct tps_info` names each rail, points to its voltage table, and stores whether DCDC2/3 use the HIGH or LOW default register.
- `struct tps6507x_pmic` owns generated regulator descriptors, the parent `tps6507x_dev`, per-rail info pointers, and an I/O mutex.
- `tps6507x_pmic_read()`, `write()`, `set_bits()`, `clear_bits()`, `reg_read()`, and `reg_write()` wrap parent MFD callbacks with locking and error logging.
- `tps6507x_pmic_ops` implements enable, disable, status, voltage selector get/set, voltage listing, and table mapping.

## Control Flow
Probe obtains the parent MFD state and optional board init data, allocates `struct tps6507x_pmic`, initializes the mutex, and loops over five rail definitions. For each rail it applies platform or OF `ti,defdcdc_default`, builds a descriptor dynamically, and registers it.

Enable/disable operations set or clear a bit in `CON_CTRL1`, with bit position derived from rail ID. Voltage selector operations switch on rail ID to choose the correct register and mask. DCDC2 and DCDC3 may use either HIGH or LOW default registers depending on `defdcdc_default`.

## Dependencies
- Parent TPS6507x MFD supplies device pointer and `read_dev`/`write_dev` callbacks.
- Platform data from `linux/regulator/tps6507x.h` or OF regulator nodes can provide init data and DCDC register preference.
- Register and mask constants come from `linux/mfd/tps6507x.h`.

## Integration Points
- Platform driver name and alias are `tps6507x-pmic`.
- Regulator names and OF matches are `VDCDC1`, `VDCDC2`, `VDCDC3`, `LDO1`, and `LDO2` under `regulators`.
- The parent MFD's `pmic` pointer is set to the allocated regulator state after successful probe.

## Risks
- The driver manually performs read-modify-write operations, so missing mutex coverage would risk lost updates; current helpers lock each transaction.
- Selector values are written unshifted after applying masks; correctness depends on masks occupying low bits for the selected registers.
- `defdcdc_default` controls which DCDC register is touched and must match external pin/strap behavior.
- `config.init_data` is assigned to the base pointer rather than per-rail element in the loop; this matches existing code but is a point to verify if platform-data behavior changes.

## Test and Build Signals
- Build with TPS6507x MFD and regulator support.
- Probe should register all five regulators from a parent platform device.
- Runtime tests should enable/disable each rail and read back `CON_CTRL1`.
- Voltage tests should cover DCDC2 and DCDC3 with both `ti,defdcdc_default` settings.
