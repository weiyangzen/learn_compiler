# Research: sources/linux/arch/nios2/Kconfig

## Purpose
Defines configuration symbols, defaults, and dependency relationships for `sources/linux/arch/nios2/Kconfig`, shaping which platform code, CPU features, and build paths become active.

## Important APIs/Data Structures
- config symbol `NIOS2`
- config symbol `GENERIC_CSUM`
- config symbol `GENERIC_HWEIGHT`
- config symbol `GENERIC_CALIBRATE_DELAY`
- config symbol `NO_IOPORT_MAP`
- config symbol `FPU`
- config symbol `ARCH_FORCE_MAX_ORDER`
- config symbol `MMU`
- config symbol `NR_CPUS`
- config symbol `NIOS2_ALIGNMENT_TRAP`

## Control Flow
- Configuration flow starts by declaring symbols in file order: `NIOS2`, `GENERIC_CSUM`, `GENERIC_HWEIGHT`, `GENERIC_CALIBRATE_DELAY`, `NO_IOPORT_MAP`, `FPU`, `ARCH_FORCE_MAX_ORDER`, `MMU`.
- Defaults then specialize behavior through: `"10"`; `"1"`; `y`; `y`; `""`.

## Dependencies
- This menu imports additional Kconfig fragments: `kernel/Kconfig.hz`, `arch/nios2/platform/Kconfig.platform`.

## Integration Points
- Configuration integration: symbol `NIOS2` can be selected or depended upon by adjacent architecture menus.
- Configuration integration: symbol `GENERIC_CSUM` can be selected or depended upon by adjacent architecture menus.
- Configuration integration: symbol `GENERIC_HWEIGHT` can be selected or depended upon by adjacent architecture menus.
- Configuration integration: symbol `GENERIC_CALIBRATE_DELAY` can be selected or depended upon by adjacent architecture menus.
- Configuration integration: symbol `NO_IOPORT_MAP` can be selected or depended upon by adjacent architecture menus.
- Configuration integration: symbol `FPU` can be selected or depended upon by adjacent architecture menus.

## Risks
- Small metadata mistakes here can remove whole objects from the build or select incompatible feature combinations without obvious local errors.

## Test/Build Signals
- Validation for this file mostly comes from `oldconfig`/`defconfig` resolution and successful architecture builds; the file itself contains no runtime tests.
