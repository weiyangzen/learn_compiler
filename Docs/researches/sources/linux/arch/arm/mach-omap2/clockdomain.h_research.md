# Research: sources/linux/arch/arm/mach-omap2/clockdomain.h

## Purpose
Defines the public data structures, flags, and function prototypes for the mach-omap2 clockdomain framework.

## Important APIs/data structures
- Clockdomain capability flags such as `CLKDM_CAN_FORCE_SLEEP`, `CLKDM_CAN_ENABLE_AUTO`, `CLKDM_MISSING_IDLE_REPORTING`, and `CLKDM_STANDBY_FORCE_WAKEUP`.
- `struct clkdm_autodep`, `struct clkdm_dep`, `struct clockdomain`, and `struct clkdm_ops`.
- Registration and runtime API prototypes for clockdomain operations, dependency management, idle control, hwmod hooks, and context save/restore.
- External declarations for SoC init functions and shared dependency tables like `gfx_24xx_wkdeps[]` and `wkup_common_clkdm`.

## Control flow
This header shapes the framework's control flow by defining the contract between generic code (`clockdomain.c`) and SoC-specific implementations/data files. It does not execute logic itself.

## Dependencies
Includes `powerdomain.h` and `clock.h`, reflecting the framework's position between power and clock management.

## Integration points
Used by the clockdomain core, SoC-specific clockdomain data tables, and low-level SoC ops implementations. The structure fields map directly onto the static table definitions in the various `clockdomains*_data.c` files.

## Risks
The structures expose many hardware-specific fields and internal counters, so misuse by consumers can break framework invariants. Comments document subtle semantics like `CLKDM_MISSING_IDLE_REPORTING`; misunderstanding them leads to wrong policy choices.

## Test/build signals
Compilation across the clockdomain core and all SoC data files is the primary signal. Runtime confidence comes from the correct behavior of the framework built on these declarations.
