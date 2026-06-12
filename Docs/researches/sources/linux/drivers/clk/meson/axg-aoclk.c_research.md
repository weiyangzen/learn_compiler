# Research: sources/linux/drivers/clk/meson/axg-aoclk.c

## Purpose
This file defines the AXG always-on clock controller, including small AO bus gates, 32 KHz generation, AO SARADC clocking, and an AO-domain reset map.

## Important APIs/data structures
- `AXG_AO_GATE()` expands to `MESON_PCLK` gates derived from the `"mpeg-clk"` parent.
- The 32 KHz path is built from `axg_ao_cts_oscin`, `axg_ao_32k_pre`, a dual-divider table, a mux, and a final gate.
- `axg_ao_clk81`, `axg_ao_saradc_mux`, `axg_ao_saradc_div`, and `axg_ao_saradc_gate` model the AO SARADC functional clock pipeline.
- `axg_ao_reset[]` maps exported reset IDs to reset bits, and `axg_ao_clkc_data` combines reset metadata with the clock export table.

## Control flow
- Like most Meson clock front ends, the file is declarative and delegates runtime registration to a generic helper.
- `meson_aoclkc_probe()` is used as the platform driver's probe entry, binding to `"amlogic,meson-axg-aoclkc"`.
- The AO provider exports both clock handles and reset lines from one controller description.

## Dependencies
- Meson AO clock helper support, regmap gates/muxes/dividers, dual-divider support, and AXG DT clock/reset binding headers.

## Integration points
- Supplies AO-domain clocks and resets used by low-power peripherals and RTC-related consumers.
- The special `axg_ao_clk81` global clock name preserves compatibility with older PWM bindings, as noted by the in-source comment.

## Risks
- The AO controller mixes normal clock supply and reset-controller duties, so bad table data can impact both domains.
- The `axg_ao_clk81` compatibility naming is intentional technical debt and can constrain cleanup of old bindings.
- The reset map is a static bit-number table; any DT binding drift would break consumer resets without compile-time warning.

## Test/build signals
- Bound through OF with a standard platform driver and `MODULE_DEVICE_TABLE`.
- Uses `MODULE_IMPORT_NS("CLK_MESON")`, signaling dependence on shared Meson infrastructure.
- No explicit tests exist; probe success plus AO peripheral functionality are the runtime validation signals.
