# Research: sources/linux/arch/arm/mach-omap1/sram.h

## Purpose
Declares the public OMAP1 SRAM helper API and exposes the internal assembly symbol metadata needed by the SRAM initialization code.

## Important APIs/data structures
- `omap_sram_reprogram_clock(u32 dpllctl, u32 ckctl)`: public wrapper for SRAM-executed clock changes.
- `omap1_sram_init()` and `omap_sram_push()` declarations.
- Internal assembly symbol declarations `omap1_sram_reprogram_clock` and `omap1_sram_reprogram_clock_sz`.

## Control flow
No runtime logic. The header defines the interface boundary between higher-level code and the SRAM services implemented in `sram-init.c` and `sram.S`.

## Dependencies
Assumes `u32` and other kernel types are already available from includers. Comments distinguish public API from low-level symbols not intended for direct use.

## Integration points
Included by OMAP1 clock and PM code that need to trigger clock reprogramming from SRAM. Also used internally by the SRAM setup path.

## Risks
The header exposes low-level symbols that callers are warned not to use directly. Misusing the assembly symbol instead of the wrapper would bypass the runtime installation checks in `sram-init.c`.

## Test/build signals
Linkage across `sram-init.c` and `sram.S` is the practical build signal. There are no direct runtime diagnostics here.
