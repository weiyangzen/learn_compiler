# Research: sources/linux/drivers/regulator/rk808-regulator.c

## Purpose
This platform driver supports regulators for the Rockchip RK80x/RK81x PMIC family. It covers RK801, RK805, RK806, RK808, RK809, RK816, RK817, and RK818 variants, selecting a descriptor table at probe based on the parent MFD variant and registering all regulators for that PMIC.

## Important APIs/Data Structures
- Descriptor macros such as `RK8XX_DESC_COM`, `RK806_REGULATOR`, `RK801_DESC`, `RK817_DESC`, and switch macros generate large regulator tables with OF names, supply names, voltage ranges, enable masks, suspend support, and ops.
- `struct rk808_regulator_data` stores optional RK808 DVS GPIOs for buck1 and buck2.
- Many `regulator_ops` tables specialize behavior by variant and rail type: RK801 buck/LDO/switch, RK806 DCDC/NLDO/PLDO, RK808 buck1/2, RK816 bucks/LDOs, RK817/RK809 bucks/LDOs/switches, and generic switches.
- Linear range tables encode non-uniform voltage selectors for RK801, RK805, RK806, RK809, RK817, RK816, RK808/RK818 LDO3, and others.

## Control Flow
Probe copies the parent OF node to the platform device, obtains the parent regmap, allocates private data, switches on `rk808->variant`, chooses the descriptor array and count, parses RK808-only DVS GPIO/polarity data when needed, then registers every descriptor with a shared config. Runtime ops are mostly regmap-backed, with special paths for RK808 buck1/2 DVS GPIO toggling, RK806 split ramp-rate MSB programming, write-mask enable status, suspend enable/disable register layouts, mode mapping, and suspend voltage registers.

## Dependencies
The file depends on the parent `linux/mfd/rk808.h` definitions for variant IDs and register constants, platform MFD instantiation, GPIO consumer APIs for RK808 DVS pins, OF regulator matching, regmap, and regulator core.

## Integration Points
The platform driver name is `rk808-regulator` and probe is forced synchronous. Regulator child names are variant-specific and are matched under a `regulators` node. The parent MFD supplies `struct rk808`, variant, and regmap. RK808 buck1/2 can use top-level indexed `dvs` GPIOs, whose polarity is mirrored into `RK808_IO_POL_REG`.

## Risks
The file supports many variants with different enable mask semantics, so descriptor/table mistakes can affect only specific PMICs. RK808 DVS GPIO voltage switching writes the inactive register then toggles GPIO, which depends on correct boot GPIO state and polarity. RK806 ramp delay is open-coded because one selector bit lives in a second register. Some `get_mode()` helpers return raw regmap errors as unsigned mode values. Unsupported variants fail probe.

## Test/Build Signals
Build with RK808 MFD, GPIO, platform, OF, regmap, and regulator support. Runtime validation should cover each variant's regulator count, voltage range mapping, enable/disable and write-mask status semantics, suspend voltage/enable behavior, RK808 DVS GPIO switching, RK806 ramp delay split bits, mode mapping, and successful registration under the parent `regulators` node.
