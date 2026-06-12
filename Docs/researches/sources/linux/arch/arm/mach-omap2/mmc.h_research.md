# Research: sources/linux/arch/arm/mach-omap2/mmc.h

## Purpose
Collects small OMAP MMC/MSDI constants and exposes the OMAP2420-only reset helper interface behind a config guard.

## Important APIs/Data Structures
- Constants:
- `OMAP24XX_NR_MMC`
- `OMAP2420_MMC_SIZE`
- `OMAP2_MMC1_BASE`
- `OMAP4_MMC_REG_OFFSET`
- Forward declaration `struct omap_hwmod`.
- `int omap_msdi_reset(struct omap_hwmod *oh)` is declared when `CONFIG_SOC_OMAP2420` is enabled; otherwise a stub returns `0`.

## Control Flow
Header only. Build-time configuration chooses whether callers link to the real `omap_msdi_reset()` in `msdi.c` or to the inline no-op stub.

## Dependencies
- Depends on `OMAP1_MMC_SIZE` being visible from broader MMC/OMAP include context.
- Tied to hwmod-based reset flow for OMAP2420 only.

## Integration Points
- Consumers can invoke `omap_msdi_reset()` unconditionally and let config gating handle whether a hardware-specific reset sequence is required.
- Also serves as a small register-layout constant source for MMC-related platform code.

## Risks
- Silent stub behavior outside OMAP2420 can hide accidental assumptions that a real reset happened.
- Minimal include isolation means missing prerequisite macros could cause compile issues if included out of expected order.

## Test/Build Signals
- Compile-time `CONFIG_SOC_OMAP2420` switch is the primary build signal.
- Runtime behavior is only meaningful when paired with `msdi.c` on OMAP2420 hardware.
