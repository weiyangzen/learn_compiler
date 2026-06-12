# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_clock_source.c

## Purpose
Implements DCE/DCN clock-source behavior for pixel clocks. It calculates legacy PLL dividers, programs pixel clocks through ATOMBIOS/DMUB paths, manages spread spectrum, controls DP DTO phase/modulo registers on newer DCN hardware, and provides clock-source function tables by generation.

## Important APIs/data structures
- Constructors: `dce110_clk_src_construct()`, `dce112_clk_src_construct()`, `dcn20_clk_src_construct()`, `dcn3_clk_src_construct()`, `dcn301_clk_src_construct()`, `dcn31_clk_src_construct()`, and `dcn401_clk_src_construct()`.
- Clock-source callbacks include `program_pix_clk`, `get_pix_clk_dividers`, `get_pixel_clk_frequency_100hz`, `override_dp_pix_clk`, and `cs_power_down`.
- Legacy math uses `struct calc_pll_clock_source`, `struct pll_settings`, `struct pixel_clk_params`, `struct spread_spectrum_data`, and `struct delta_sigma_data`.
- `video_optimized_pixel_rates[]` and `look_up_in_video_optimized_rate_tlb()` normalize common 1000/1001 video rates.

## Control flow
For DCE110, requested clocks are adjusted by VBIOS, spread-spectrum data is selected by signal type, PLL feedback/reference/post dividers are searched within tolerance, then ATOMBIOS programs the PLL. HDMI deep-color resync and optional spread spectrum are applied after programming. DCE112/DCN paths simplify divider calculation and rely more on BIOS or DTO programming. DCN3/DCN31 directly programs DP DTO phase/modulo for DP/virtual signals, while TMDS paths still call BIOS. DCN401 uses DCCG `set_dp_dto()` for non-TMDS and disables DTO before TMDS BIOS programming.

## Dependencies
Depends on DC clock-source core types, BIOS function tables, DCCG, clock manager fields such as `dprefclk_khz`, fixed-point helpers, generated register metadata, and ATOMBIOS spread-spectrum/pixel-clock parameter structures.

## Integration points
Resource pools construct one or more clock sources and expose them through `struct clock_source`. Stream/resource validation calls divider callbacks, pipe programming calls `program_pix_clk`, and vblank synchronization can read or override DP DTO state. BIOS firmware info seeds PLL ranges and external DP clock frequency.

## Risks
PLL math has several unit conversions between 100 Hz, kHz, and fractional feedback precision. The tolerance-increase loop depends on valid divider ranges. DCN DTO programming indexes arrays by controller id, so invalid controller mapping can write wrong pipe registers. Video-optimized rate matching changes DTO ratios near common clocks. Spread-spectrum table parsing must handle firmware precision and invalid HDMI percentages.

## Test/build signals
Build coverage comes from compiling DCE clock-source objects with generated register tables for each ASIC. Runtime signals include stable HDMI/DVI pixel clocks, accurate DP DTO rates, correct 1000/1001 video timings, spread-spectrum behavior, vblank synchronization compatibility, and successful PLL power-down. No file-local tests are present.
