# Research: sources/linux/arch/arm/mach-omap2/clock2xxx.h

## Purpose
Provides the minimal OMAP2xxx-specific clock API shared between the OMAP2 clock helper files.

## Important APIs/data structures
- `omap2xxx_clk_get_core_rate()` declaration.
- Inclusion of the generic mach-omap2 `clock.h` constants.

## Control flow
None. It is a thin declaration header.

## Dependencies
Depends on the generic clock header and generic clk-provider types.

## Integration points
Used by OMAP2xxx clock helper files such as `clkt2xxx_dpllcore.c` and `clkt2xxx_virt_prcm_set.c` to share the core-rate accessor.

## Risks
Minimal. The main failure mode would be API drift between declaration and implementation.

## Test/build signals
Compilation and linkage of OMAP2xxx clock helper files provide the only direct signals.
