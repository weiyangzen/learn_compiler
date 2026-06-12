# Research: sources/linux/arch/powerpc/platforms/44x/idle.c

## Purpose
Provides the default non-CPM idle implementation for 44x systems. It either installs a wait-state based power-save hook or leaves idle spinning when requested on the kernel command line.

## Important APIs/Data Structures
- `ppc44x_idle()`: enters MSR wait state and restores the original MSR on wake.
- `mode_spin`: early-parameter-controlled flag.
- `ppc44x_idle_init()`: installs `ppc_md.power_save`.

## Control Flow
- `early_param("idle", idle_param)` parses `idle=spin`; when present, it disables the power-save hook.
- `arch_initcall(ppc44x_idle_init)` installs `ppc44x_idle()` as the architecture idle callback unless spin mode was requested.

## Dependencies
- Machine descriptor `ppc_md.power_save`.
- CPU MSR accessors and early parameter parsing.

## Integration Points
- Used only when `cpm.o` is not selected in the 44x Makefile.
- Shapes system-wide idle behavior for simple 44x boards.

## Risks
- Wait-state entry is intentionally minimal and platform-generic, so it omits any deeper chip-specific gating.
- `idle=spin` is global and easy to overlook when debugging power behavior.

## Test/Build Signals
- Build signal is inclusion when `CONFIG_PPC4xx_CPM` is not set.
- Runtime signals include observable idle power behavior differences between default wait mode and `idle=spin`.
