# Research: sources/linux/drivers/iio/proximity/Makefile

## Purpose
This Makefile maps IIO proximity/lightning/distance Kconfig symbols to the object files compiled into the kernel or modules.

## Important APIs/Data Structures
The build rules are `obj-$(CONFIG_...) += ...`. Listed objects include `as3935.o`, `cros_ec_mkbp_proximity.o`, `d3323aa.o`, `hx9023s.o`, `irsd200.o`, `isl29501.o`, `pulsedlight-lidar-lite-v2.o`, `mb1232.o`, `ping.o`, `rfd77402.o`, `srf04.o`, `srf08.o`, Semtech SX objects, `vcnl3020.o`, VL53L0X/VL53L1X objects, and `aw96103.o`.

## Control Flow
There is no runtime control flow. At build time, enabled configuration symbols determine which source files produce objects.

## Dependencies
This file depends on Kconfig symbols defined in the proximity Kconfig. Each selected object also depends on its driver source and any helpers selected by Kconfig.

## Integration Points
It is the build integration point for all proximity drivers in this directory. The comment requests alphabetical ordering for new entries, and the Makefile must remain synchronized with Kconfig.

## Risks
`obj-$(CONFIG_AW96103) += aw96103.o` requires a matching Kconfig symbol. If absent, the driver cannot be selected through normal configuration even though the build rule exists. Ordering comments are cosmetic but help reduce merge conflicts and lookup mistakes.

## Test/Build Signals
Use `make M=drivers/iio/proximity` or full kernel builds under `allmodconfig` to catch missing symbols and object dependencies. Verify each enabled Kconfig symbol produces the expected module name.

