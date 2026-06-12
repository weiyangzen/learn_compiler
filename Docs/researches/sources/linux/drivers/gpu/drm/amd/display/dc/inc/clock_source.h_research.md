# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/clock_source.h

## Purpose
`clock_source.h` defines the abstraction for display pixel clock sources and PLL divider calculation. It describes input pixel-clock parameters, spread-spectrum/de-spread metadata, PLL settings, and the function table used to program or query a clock source.

## Important APIs/data structures
`struct spread_spectrum_data`, `struct delta_sigma_data`, and `struct csdp_ref_clk_ds_params` describe spread-spectrum and DP reference-clock de-spread inputs. `struct pixel_clk_flags` packs flags controlling SS, blanking, pixel-clock programming, ID clock programming, and YCbCr 4:2:0 support.

`struct pixel_clk_params` carries requested pixel/symbol clocks, DP ref clock, encoder object ID, signal/controller identifiers, color depth, pixel encoding, de-spread parameters, flags, and DIO pixels per cycle. `struct pll_settings` stores calculated, adjusted, and actual pixel clocks plus VCO, reference divider, feedback divider, post divider, SS percentage, and external clock selection.

`struct calc_pll_clock_source_init_data` and `struct calc_pll_clock_source` hold PLL search bounds and fractional feedback precision. `struct clock_source_funcs` provides `cs_power_down`, `program_pix_clk`, `get_pix_clk_dividers`, `get_pixel_clk_frequency_100hz`, and `override_dp_pix_clk`. `struct clock_source` stores the function table, DC context, source ID, and DP-clock-source flag.

## Control flow
Resource allocation chooses a clock source, fills `pixel_clk_params`, calls divider calculation, then programs the pixel clock using `program_pix_clk`. Query and override paths support DP pixel-clock tuning and diagnostics.

## Dependencies
The header includes `dc_types.h`, graphics object IDs, and BIOS parser types. It depends on enums such as `signal_type`, `controller_id`, `dc_color_depth`, `dc_pixel_encoding`, `dp_link_encoding`, and `clock_source_id`.

## Integration points
`pipe_ctx` in `core_types.h` stores a `clock_source`, `pixel_clk_params`, and `pll_settings`. HW sequencer link-output and clock-programming paths consume these definitions.

## Risks
Clock units are mixed: requested pixel clocks use 100 Hz, symbol/ref clocks use KHz, and some APIs name KHz while returning 100 Hz-style values. Incorrect unit conversion or SS/de-spread handling can cause link-training failures, audio timing issues, or mode rejection.

## Test/build signals
Compilation should verify all ASIC clock-source implementations fill the vtable. Runtime signals include stable modesets across HDMI/DP/eDP, correct reported pixel clock, successful link training, correct 4:2:0 modes, and no regressions when spread spectrum is enabled.
