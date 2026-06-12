# Research: sources/linux/arch/arm/mach-omap2/prm-regbits-33xx.h

## Purpose
This header defines AM33xx PRM bitfields for power-state control, memory-bank retention/on-state handling, global software reset, and logic-state reporting.

## Important APIs/data structures
- Power/logic state masks such as `AM33XX_LASTPOWERSTATEENTERED_MASK`, `AM33XX_LOGICSTATEST_MASK`, and `AM33XX_LOWPOWERSTATECHANGE_MASK`.
- Memory-bank masks for MPU, GFX, PRUSS, PER, and RAM banks.
- Software reset bits like `AM33XX_RST_GLOBAL_WARM_SW_MASK` and `AM33XX_RST_GLOBAL_COLD_SW_MASK`.

## Control flow
Declarative only. `prm33xx.c` uses these masks when implementing powerdomain ops, clearing prior state, and issuing global resets.

## Dependencies
- Includes `prm.h` for generic PRM constants.
- Used primarily by AM33xx PRM implementation.

## Integration points
- `am33xx_pwrdm_*` helpers in `prm33xx.c` shift and mask state fields defined here.
- Reset-control paths also consume the global reset bits.

## Risks
- Bank-specific masks must align with each `powerdomain` description; mismatches return `-EINVAL` or program the wrong field.
- Some fields are single-bit retention settings while others are multi-bit power-state settings, so generic shifting code must be precise.

## Test/build signals
- Compile-time inclusion in `prm33xx.c`.
- Runtime signal through AM33xx suspend/resume, memory-bank state programming, and software reset behavior.
