# Research: sources/linux/sound/soc/codecs/tlv320aic32x4-clk.c

## Purpose
`tlv320aic32x4-clk.c` exposes the TLV320AIC32x4/TAS2505 internal clock tree to the Linux common clock framework. It models the codec PLL, codec clock input mux, ADC/DAC dividers, and bit-clock divider so the main codec driver can program sample-rate-dependent clocks with `clk_set_rate()` and parent selection calls.

## Important APIs/Data Structures
- `struct clk_aic32x4` wraps `struct clk_hw` with the owning device, regmap, and register backing a clock node.
- `struct clk_aic32x4_pll_muldiv` stores PLL P/R/J/D multiplier and divider fields.
- `struct aic32x4_clkdesc` describes clock name, parents, ops, and backing register.
- `aic32x4_pll_ops`, `aic32x4_codec_clkin_ops`, `aic32x4_div_ops`, and `aic32x4_bdiv_ops` implement CCF callbacks.
- `aic32x4_register_clocks()` is the exported entry point used by the codec probe path.

## Control Flow
Clock registration starts in `aic32x4_register_clocks()`, which rewrites the default `"mclk"` parent names to the actual platform MCLK name and registers each descriptor. PLL callbacks calculate P/R/J/D, write `AIC32X4_PLLPR`, `AIC32X4_PLLJ`, `AIC32X4_PLLDMSB`, and `AIC32X4_PLLDLSB`, then wait 10 ms for stability. Divider callbacks enable or disable `AIC32X4_DIVEN`, calculate integer divisors, and program the common divider mask in NDAC, MDAC, NADC, MADC, or BCLKN. Mux callbacks update `AIC32X4_CLKMUX` or `AIC32X4_IFACE3` parent-select fields.

## Dependencies
- Linux CCF APIs from `linux/clk-provider.h` and `linux/clkdev.h`.
- Regmap access to the codec's paged register map.
- Register and bit definitions from `tlv320aic32x4.h`.
- Kernel integer math helpers such as `DIV_ROUND_UP_ULL()` and `do_div()`.

## Integration Points
- `tlv320aic32x4.c` calls `aic32x4_register_clocks()` during codec probe.
- DAI setup later obtains `"pll"`, `"codec_clkin"`, `"nadc"`, `"madc"`, `"ndac"`, `"mdac"`, and `"bdiv"` by name.
- `clk_hw_register_clkdev()` makes the internal clocks discoverable with the codec device name.
- Parent names depend on the device-tree `clock-names` entry parsed by the main codec driver.

## Risks
- `clk_aic32x4_pll_get_parent()` reads `AIC32X4_PLLPR` while parent selection is stored in `AIC32X4_CLKMUX`, so parent reporting can disagree with programming.
- `aic32x4_register_clk()` ignores failures from `clk_hw_register_clkdev()` and `aic32x4_register_clocks()` ignores individual `aic32x4_register_clk()` return values.
- PLL/divider calculations round upward and reject only coarse limits, so unusual MCLK/sample-rate combinations may fail in higher-level hw_params.
- The descriptor array is static and parent-name pointers are rewritten at runtime, which assumes one effective configuration at a time.

## Test/Build Signals
- Build requires common clock, regmap, and the AIC32x4 codec module objects to link together.
- Probe logs or clock debugfs should show registered clocks named `pll`, `codec_clkin`, `ndac`, `mdac`, `nadc`, `madc`, and `bdiv`.
- Runtime validation is PCM playback/capture at supported rates while confirming `clk_set_rate()` succeeds and no "Could not set clocks" error is emitted by the main driver.
