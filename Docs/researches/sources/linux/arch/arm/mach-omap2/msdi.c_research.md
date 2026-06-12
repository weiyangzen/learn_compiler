# Research: sources/linux/arch/arm/mach-omap2/msdi.c

## Purpose
Implements the special reset sequence required for the OMAP2420 MSDI IP block, compensating for hardware behavior not documented in the TRM.

## Important APIs/Data Structures
- `int omap_msdi_reset(struct omap_hwmod *oh)` is the sole public routine.
- Register/bit definitions:
- `MSDI_CON_OFFSET`
- `MSDI_CON_POW_MASK`
- `MSDI_CON_CLKD_MASK`
- `MSDI_CON_CLKD_SHIFT`
- `MSDI_TARGET_RESET_CLKD`

## Control Flow
`omap_msdi_reset()` first issues a hwmod soft reset. It then writes the MSDI `CON` register with power enabled and the lowest practical clock divisor, because reset completion depends on both fields being asserted. It polls the module `SYSS_RESETDONE` bit using `omap_test_timeout()`, logs success or timeout, then clears the temporary clock divisor bits before returning.

## Dependencies
- OMAP hwmod framework for `omap_hwmod_softreset()`, `omap_hwmod_write()`, and `omap_hwmod_read()`.
- PRM/common reset macros such as `SYSS_RESETDONE_MASK` and `MAX_MODULE_SOFTRESET_WAIT`.
- Declared through `mmc.h` so MMC-related callers can use it.

## Integration Points
- Intended for OMAP2420 MMC/MSDI device setup where normal hwmod reset is insufficient.
- Relies on the hwmod class carrying valid `sysc->syss_offs` metadata.

## Risks
- The reset recipe is based on empirical/undocumented hardware behavior; future maintenance is vulnerable if hwmod metadata or register semantics change.
- The function always returns `0`, even after timeout, so callers cannot distinguish a softreset failure except via logs.

## Test/Build Signals
- Debug and warning logs provide the only runtime success signal.
- Built only when OMAP2420 support is enabled and paired with the declaration in `mmc.h`.
