# Research: sources/linux/arch/arm/mach-mvebu/kirkwood.h

## Purpose
This header centralizes machine-local constants, macros, and declarations used by the `mach-mvebu` platform code. It provides compile-time contracts for address maps, register layouts, helper APIs, or inter-file interfaces rather than executing runtime logic by itself.

## Important APIs/Data Structures
- Key local interfaces: macros/constants `KIRKWOOD_REGS_PHYS_BASE`, `DDR_PHYS_BASE`, `BRIDGE_PHYS_BASE`, `DDR_OPERATION_BASE`, `CPU_CONFIG_PHYS`, `CPU_CONFIG_ERROR_PROP`, `CPU_CONTROL_PHYS`, `MEMORY_PM_CTRL_PHYS`

## Control Flow
There is no direct runtime flow in this header. Runtime behavior appears when other machine files include these macros or prototypes and then use them to access registers, branch to helpers, or share data contracts.

## Dependencies
The file has no explicit include dependencies of its own, so its main dependencies are the Kconfig and Kbuild infrastructure that consumes it.

## Integration Points
Its integration point is mainly as a local include or compilation unit for the surrounding machine directory.

## Risks
Because the file defines shared constants and declarations, the main risks are stale register offsets, mismatched macro semantics between C and assembly users, and hidden coupling that propagates breakage across multiple machine files.

## Test/Build Signals
- No self-tests are defined in the file; validation depends on successful compile, link, and platform boot behavior on matching hardware
