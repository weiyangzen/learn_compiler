# Research: sources/linux/arch/arm/mach-omap2/prm-regbits-24xx.h

## Purpose
This header defines OMAP24xx-specific PRM register bitfields used by reset, clockdomain, wakeup, and low-power code.

## Important APIs/data structures
- Force-state, auto-idle, clockout, and reset-source masks such as `OMAP24XX_FORCESTATE_MASK`, `OMAP24XX_AUTOIDLE_MASK`, and `OMAP24XX_EXTWMPU_RST_SHIFT`.
- Wake dependency and device-specific enable bits reused by PRM and CM code.

## Control flow
Declarative only. The masks are consumed by `prm2xxx.c` and `prm2xxx_3xxx.c` to translate OMAP2 power states, drive FORCESTATE sleep/wakeup operations, and map reset sources.

## Dependencies
- Includes `prm2xxx.h` for related register offsets.
- Shared by OMAP2 PRM and clockdomain code.

## Integration points
- `omap2xxx_prm_reset_src_map` in `prm2xxx.c` uses the reset shifts from here.
- `omap2xxx_clkdm_sleep()` and wakeup logic use `OMAP24XX_FORCESTATE_MASK`.

## Risks
- OMAP24xx power-state encoding differs from later chips; these masks cannot be reused generically.
- Raw shift/mask macros make silent bitfield misuse possible.

## Test/build signals
- Compile-time signal through inclusion in OMAP2 PRM sources.
- Runtime signal via correct reset-source decoding and FORCESTATE-based idle control.
