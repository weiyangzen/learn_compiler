# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun5i.c

## Purpose
This file implements the legacy sun5i-family CCU support for A10s, A13, and GR8 variants. It defines the shared clock tree, publishes variant-specific exported clock maps, provides reset mappings, and registers the CCU very early through `CLK_OF_DECLARE` instead of a platform driver.

## Important APIs/Data Structures
- Legacy PLL and bus/root clocks are modeled with `struct ccu_nkmp`, `struct ccu_nm`, `struct ccu_mult`, `struct ccu_nk`, `struct ccu_div`, and `struct ccu_mux`.
- `pll_audio_sdm_table[]` captures the sigma-delta settings for exact audio-family rates.
- `sun5i_a10s_ccu_clks[]` is the shared clock registration list used across multiple variants.
- `sun5i_a10s_hw_clks`, `sun5i_a13_hw_clks`, and `sun5i_gr8_hw_clks` are variant-specific exported clock arrays.
- `sun5i_a10s_ccu_desc`, `sun5i_a13_ccu_desc`, and `sun5i_gr8_ccu_desc` pair the shared clocks with variant-specific exports.
- `sun5i_a10s_ccu_resets[]` supplies reset mappings reused by the descriptors.

## Control Flow
- The file defines the shared clock topology once, then instantiates separate exported clock descriptors for each compatible variant.
- `sun5i_ccu_init()` maps registers from the device node using `of_io_request_and_map()`, forces the audio PLL 1x divider to 1, and switches AHB to use `pll-periph` instead of CPU/AXI to avoid cpufreq-induced instability.
- `sun5i_ccu_init()` then calls `of_sunxi_ccu_probe()` to register clocks/resets from the provided descriptor.
- Three `CLK_OF_DECLARE` hooks dispatch to `sun5i_ccu_init()` with the appropriate descriptor for `"allwinner,sun5i-a10s-ccu"`, `"allwinner,sun5i-a13-ccu"`, and `"nextthing,gr8-ccu"`.

## Dependencies
- Uses Linux clock/provider, IO, and OF-address APIs, but not the newer platform-driver/module path.
- Depends on sunxi-ng helpers from `ccu_common.h`, `ccu_reset.h`, `ccu_div.h`, `ccu_gate.h`, `ccu_mp.h`, `ccu_mult.h`, `ccu_nk.h`, `ccu_nkm.h`, `ccu_nkmp.h`, `ccu_nm.h`, `ccu_phase.h`, and `ccu_sdm.h`.
- Includes `ccu-sun5i.h` for internal numbering.

## Integration Points
- Acts as an early-boot clock provider for three related legacy SoC variants.
- Integrates with DT through `CLK_OF_DECLARE` rather than normal module/platform probing, so availability is tied to early OF clock init ordering.
- Exports clocks to legacy sun5i-family peripheral drivers and provides reset-controller mappings.

## Risks
- Early-init registration means failures happen before normal driver probing infrastructure is available, which can complicate debugging.
- The shared clock list with variant-specific `hw_clks` descriptors reduces duplication but raises the risk of variant-specific omissions or wrong exported IDs.
- Probe-time AHB parent forcing encodes a policy choice to protect HS timer and other consumers from cpufreq side effects; changing CPU clock behavior could invalidate that assumption.
- The code mixes datasheet corrections, inferred behavior, and legacy conventions, which increases maintenance friction compared with newer per-SoC drivers.

## Test/Build Signals
- Build signals include successful compilation of all three descriptors and linkage of the `CLK_OF_DECLARE` setup functions.
- Runtime signals come from early boot successfully mapping the CCU node, printing no mapping error, and allowing downstream clock consumers to probe.
- Variant coverage depends on DT compatible matching during OF clock initialization rather than module autoloading.
