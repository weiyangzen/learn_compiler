# Research: sources/linux/drivers/firmware/samsung/Makefile

## Purpose
This Makefile assembles the Samsung Exynos ACPM protocol driver from its core protocol, PMIC helper, and DVFS helper source files.

## Important APIs/Data Structures
The key composite target is `acpm-protocol.o`. Its object list contains `exynos-acpm.o`, `exynos-acpm-pmic.o`, and `exynos-acpm-dvfs.o`. The composite is built when `CONFIG_EXYNOS_ACPM_PROTOCOL` is enabled.

## Control Flow
Kbuild links the three implementation objects into one driver object, ensuring the core protocol can install operation pointers to the PMIC and DVFS helpers during probe. There is no runtime control flow in the Makefile.

## Dependencies
The Makefile depends on the Kconfig symbol and Kbuild composite-object rules. All three constituent files share local headers `exynos-acpm.h`, `exynos-acpm-pmic.h`, and `exynos-acpm-dvfs.h`.

## Integration Points
This file binds the helper implementations to the core driver. If a new ACPM service helper is added to the handle ops, it would likely need to be added to this composite object list.

## Risks
Because PMIC and DVFS helpers are always linked into the ACPM protocol object, compile errors in either helper break the entire protocol driver even if a platform only uses one service. Object ordering is straightforward and should not affect symbol resolution.

## Test/Build Signals
Successful build of `CONFIG_EXYNOS_ACPM_PROTOCOL=m` or built-in should produce `acpm-protocol.o` from all three listed objects. Link errors would indicate missing helper declarations or mismatched operation-table definitions.
