# Research: sources/linux/drivers/pmdomain/renesas/rcar-sysc.h

## Purpose
This header defines the shared data contract between Renesas R-Car/RZ SoC-specific SYSC tables and the common `rcar-sysc.c` generic PM-domain provider.

## Important APIs/Data Structures
The key flags are `PD_CPU`, `PD_SCU`, `PD_NO_CR`, `PD_OFF_DELAY`, plus aliases `PD_CPU_CR`, `PD_CPU_NOCR`, and `PD_ALWAYS_ON`. `struct rcar_sysc_area` describes one power area using a name, register-channel offset, channel bit, interrupt/provider ID, parent ID, and flags. `struct rcar_sysc_info` groups all areas and optional external request mask configuration.

## Control Flow
This header has no executable flow. At build time, SoC table files include it to construct `struct rcar_sysc_info` instances. At boot, `rcar-sysc.c` reads those descriptors from its OF match table and creates genpd domains.

## Dependencies
It depends only on Linux integer and bit types, but the IDs placed in `isr_bit` fields come from separate dt-binding headers included by each SoC file.

## Integration Points
The external declarations for `r8a7742_sysc_info` through `r8a77995_sysc_info` are consumed by `rcar-sysc.c`. Device-tree provider indices must match the `isr_bit` values described by `struct rcar_sysc_area`.

## Risks
Changing flag values or structure layout breaks every SoC table and can make the shared driver power-cycle CPU or always-on areas incorrectly. External declarations must stay synchronized with actual table definitions and Kconfig-guarded match entries.

## Test/Build Signals
Compile any `CONFIG_SYSC_R8A*` option with `CONFIG_SYSC_RCAR` enabled. Undefined symbol errors, structure initializer warnings, or device-tree provider index mismatches indicate header/table contract drift.
