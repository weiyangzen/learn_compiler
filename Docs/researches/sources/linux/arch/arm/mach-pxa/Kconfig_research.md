# Research: sources/linux/arch/arm/mach-pxa/Kconfig

## Purpose
- Architecture configuration menu for the legacy PXA machine layer. It defines which SoC families, DT entry points, and old board files are built, and pulls in the low-level subsystems that those objects rely on.

## Important APIs/Data Structures
- The file is mostly declarative; the important surface is its macro set and the exported declarations that other machine files compile against.

## Control Flow
- Kconfig first exposes `ARCH_PXA`, then layers in DT machine options, legacy board-file selections, and hidden SoC-family booleans such as `PXA25x`, `PXA27x`, and `PXA3xx`.
- The resulting symbol graph drives which machine objects are even compiled and which lower-level subsystems are selected automatically.

## Dependencies
- The file has no meaningful local include graph beyond the standard kernel build environment.

## Integration Points
- The integration surface is primarily compile-time: other machine sources include this file's declarations and macros to stay in sync.

## Risks
- The main risk is maintenance drift in old machine code that depends on compile-time constants more than runtime discovery.

## Test/Build Signals
- Build signal is configuration reachability: selecting `ARCH_PXA` and the relevant board/SoC symbols must produce the expected object set without unmet dependencies.
