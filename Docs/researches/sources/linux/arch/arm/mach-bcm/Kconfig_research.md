# Research: sources/linux/arch/arm/mach-bcm/Kconfig

## Purpose
- Declares configuration switches for this ARM platform slice and documents which SoC or board features can be compiled in.

## Important APIs/Data Structures
- Defines user-visible Kconfig symbols such as ARCH_BCM, ARCH_BCM_IPROC, ARCH_BCM_CYGNUS, ARCH_BCM_HR2, ARCH_BCM_NSP, ARCH_BCM_5301X, ARCH_BCM_MOBILE, ARCH_BCM_281XX.

## Control Flow
- Kconfig evaluation gates whether the directory Makefile can contribute objects and whether downstream code sees the corresponding `CONFIG_*` symbols.

## Dependencies
- No strong file-local signal beyond the surrounding ARM subsystem conventions.

## Integration Points
- Integrates with the ARM architecture menu so platform support is only visible when the expected CPU generation or DT-only environment is enabled.

## Risks
- Incorrect dependency or `select` wiring can build unsupported combinations or hide required low-level support from the target SoC family.

## Test/Build Signals
- Primary build signal is successful `Kconfig` resolution for the declared symbols and the appearance of matching `CONFIG_*` values in generated configuration.
