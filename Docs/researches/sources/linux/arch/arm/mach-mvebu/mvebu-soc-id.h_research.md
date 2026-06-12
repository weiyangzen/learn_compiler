# Research: sources/linux/arch/arm/mach-mvebu/mvebu-soc-id.h

## Purpose
This header centralizes machine-local constants, macros, and declarations used by the `mach-mvebu` platform code. It provides compile-time contracts for address maps, register layouts, helper APIs, or inter-file interfaces rather than executing runtime logic by itself.

## Important APIs/Data Structures
- Key local interfaces: functions `mvebu_get_soc_id()`; macros/constants `__LINUX_MVEBU_SOC_ID_H`, `MV78230_DEV_ID`, `MV78260_DEV_ID`, `MV78460_DEV_ID`, `MV78XX0_A0_REV`, `MV78XX0_B0_REV`, `ARMADA_370_DEV_ID`, `ARMADA_370_A1_REV`

## Control Flow
There is no direct runtime flow in this header. Runtime behavior appears when other machine files include these macros or prototypes and then use them to access registers, branch to helpers, or share data contracts.

## Dependencies
The file has no explicit include dependencies of its own, so its main dependencies are the Kconfig and Kbuild infrastructure that consumes it.

## Integration Points
Neighboring machine files consume helpers such as `mvebu_get_soc_id()`.

## Risks
Because the file defines shared constants and declarations, the main risks are stale register offsets, mismatched macro semantics between C and assembly users, and hidden coupling that propagates breakage across multiple machine files.

## Test/Build Signals
- No self-tests are defined in the file; validation depends on successful compile, link, and platform boot behavior on matching hardware
