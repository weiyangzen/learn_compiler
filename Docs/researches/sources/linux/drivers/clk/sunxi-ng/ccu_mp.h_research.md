# Research: sources/linux/drivers/clk/sunxi-ng/ccu_mp.h

## Purpose
This header defines the M/P divider clock class for SUNXI CCU and the macro constructors for plain, post-divided, dual-divider, parent-data, and MMC-specific variants.

## Important APIs/Data Structures
- `struct ccu_mp` contains an enable bit, `m` and `p` divider descriptors, mux metadata, optional `fixed_post_div`, and `struct ccu_common`.
- Macro families include `SUNXI_CCU_MP_WITH_MUX_GATE`, `...POSTDIV`, `...DUALDIV`, parent-data variants, and `SUNXI_CCU_MP_MMC_WITH_MUX_GATE`.
- `hw_to_ccu_mp()` downcasts framework state.
- Declares exported `ccu_mp_ops` and `ccu_mp_mmc_ops`.

## Control Flow
- Macro variants encode feature-bit combinations such as `CCU_FEATURE_FIXED_POSTDIV`, `CCU_FEATURE_DUAL_DIV`, and `CCU_FEATURE_MMC_TIMING_SWITCH`.
- The MMC macro also forces `CLK_GET_RATE_NOCACHE` because timing-mode changes alter the effective rate dynamically.

## Dependencies
- Linux bitops and clock-provider APIs.
- Local `ccu_common.h`, `ccu_div.h`, `ccu_mult.h`, and `ccu_mux.h`.

## Integration Points
- Included by SoC-specific CCU drivers to declare M/P and MMC clocks.
- Consumed by `ccu_mp.c`.

## Risks
- The macro surface is broad and feature-rich; selecting the wrong variant can silently change divider interpretation or effective-rate behavior.
- MMC clocks look structurally similar to ordinary MP clocks but require different caching semantics and wrapper ops.

## Test/Build Signals
- Build signal is successful macro expansion across SoC CCU files.
- Runtime signal is correct feature-bit interpretation by `ccu_mp.c`.
