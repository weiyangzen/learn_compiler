# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun6i-rtc.c

## Purpose
This file implements the RTC-domain CCU support used by newer Allwinner variants such as H616, R329, and A523. It models the internal oscillator (`iosc`), derived 32 kHz outputs, optional external 32 kHz gating, RTC 32 kHz muxing, and the variant-specific fanout clock exported from the RTC block.

## Important APIs/Data Structures
- `struct sun6i_rtc_match_data` captures SoC feature variation: optional external 32 kHz clock, IOSC calibration support, RTC mux simplification, and fanout-parent layout.
- Custom `clk_ops` for `iosc` and `iosc-32k` implement enable/disable, calibration-aware rate calculation, and accuracy reporting.
- `struct ccu_common iosc_clk` and `iosc_32k_clk` provide nonstandard clocks that are not expressed purely with the regular CCU macros.
- `osc32k_clk`, `rtc_32k_clk`, `osc24M_32k_clk`, and `osc32k_fanout_clk` are mux/gate objects composing the RTC clock topology.
- `sun6i_rtc_ccu_hw_clks` exports the RTC-domain clocks through a onecell provider.
- `sun6i_rtc_ccu_desc` is the descriptor passed into the generic sunxi CCU probe helper.

## Control Flow
- Static initialization defines the raw IOSC clock, a derived `iosc-32k`, optional `ext-osc32k-gate`, the `osc32k` mux, the 24 MHz divided 32 kHz output, the critical `rtc-32k` mux, and an `osc32k-fanout` mux.
- `sun6i_rtc_ccu_probe()` first matches only newer RTC compatibles; if the device is not one of those variants, it returns `0` without registering anything.
- Probe loads `sun6i_rtc_match_data`, records whether calibration is available, optionally acquires the external 32 kHz parent clock, and either links that parent into `ext_osc32k` or removes the export if no parent exists.
- Probe conditionally reduces the RTC 32 kHz mux to one parent for H616-style hardware, configures the fanout clock's parent-data array dynamically, then calls `devm_sunxi_ccu_probe()`.
- Rate/accuracy callbacks branch on calibration enable bits so the same clock object can represent fixed-rate and calibrated behavior.

## Dependencies
- Linux clock framework, OF matching, device model, and MMIO access helpers.
- sunxi-ng CCU helpers from `ccu_common.h`, `ccu_div.h`, `ccu_gate.h`, and `ccu_mux.h`.
- Public sunxi clock interface `<linux/clk/sunxi-ng.h>`.
- Local ID definitions in `ccu-sun6i-rtc.h`.

## Integration Points
- Matches `allwinner,sun50i-h616-rtc`, `allwinner,sun50i-r329-rtc`, and `allwinner,sun55i-a523-rtc`.
- Exports low-speed clocks used by RTC, power-management, and always-on consumers that need 32 kHz or IOSC sources.
- Integrates with DT through optional input clocks, including backward compatibility for older bindings where `ext-osc32k` may be unnamed.
- Uses `devm_clk_get_optional()` and raw `clk_hw` linkage to attach an external parent when present.

## Risks
- The driver mutates shared static init data during probe, including parent counts and exported `hws` entries. That is acceptable for single-instance use but is fragile if reused concurrently for multiple incompatible instances.
- Calibration handling assumes a calibrated source is accurate; if hardware calibration is bad or incomplete, reported accuracy may be overly optimistic.
- Returning `0` for unmatched RTC compatibles makes this helper intentionally silent for older hardware, which is subtle and easy to misread as success rather than a no-op path.
- Optional external clock handling changes whether `CLK_EXT_OSC32K_GATE` is exported at all, so consumers must match the actual hardware description.

## Test/Build Signals
- Build signals include successful compilation of custom `clk_ops`, variant match tables, and the onecell export table.
- Runtime signals include successful compatible matching, optional parent acquisition, correct parent-count adjustment, and successful `devm_sunxi_ccu_probe()`.
- Functional validation would come from correct `clk_get_rate()` behavior for `iosc`, `iosc-32k`, `osc32k`, and `rtc-32k`, especially across calibrated and non-calibrated variants.

