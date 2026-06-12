# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dpio_phy.c

## Purpose

`intel_dpio_phy.c` implements DPIO display PHY setup for Valleyview (VLV), Cherryview (CHV), Broxton (BXT), and Gemini Lake (GLK) display outputs. These PHYs do not follow the normal direct-MMIO-only display programming model: VLV/CHV use IOSF sideband DPIO register access, while BXT/GLK use the BXT DPIO PHY register model. The file handles port-to-PHY/channel mapping, PHY power/reset sequencing, RCOMP/GRC calibration handling, signal-level programming, lane latency optimization, lane resets, clock routing, and port-ready waits.

The file is tightly tied to display modeset sequencing. It provides the PHY-side setup that DDI, DP, HDMI, and DPLL code need before and after enabling PLLs and encoders.

## Important APIs and Data Structures

- `struct bxt_dpio_phy_info`: BXT/GLK static descriptor for each PHY. It records whether a PHY has one or two channels, which other PHY supplies RCOMP/GRC calibration, power-on bit mask, reset delay, and channel-to-port mapping.
- `bxt_dpio_phy_info[]` and `glk_dpio_phy_info[]`: per-platform PHY topology tables. BXT maps PHY0 to ports B/C and PHY1 to port A; GLK has separate single-channel PHYs for ports B, A, and C.
- `bxt_port_to_phy_channel()`: maps an `enum port` to `enum dpio_phy` and `enum dpio_channel`.
- `bxt_dpio_phy_init()` / `bxt_dpio_phy_uninit()`: power and reset BXT/GLK PHYs, including RCOMP source PHY bring-up when calibration must be copied.
- `bxt_dpio_phy_is_enabled()` / `bxt_dpio_phy_verify_state()`: inspect power/reset/calibration/programming state.
- `bxt_dpio_phy_set_signal_levels()`: programs per-lane BXT TX margin, scale, and deemphasis from DDI buffer translation entries.
- `bxt_dpio_phy_calc_lane_lat_optim_mask()`, `bxt_dpio_phy_set_lane_optim_mask()`, `bxt_dpio_phy_get_lane_lat_optim_mask()`: calculate and program BXT latency optimization bits by active lane count.
- `vlv_dig_port_to_channel()`, `vlv_dig_port_to_phy()`, `vlv_pipe_to_phy()`, `vlv_pipe_to_channel()`: VLV/CHV mapping helpers where common lanes generally map to pipes and PCS/TX lanes map to ports.
- CHV APIs: `chv_set_phy_signal_level()`, `chv_data_lane_soft_reset()`, `chv_phy_pre_pll_enable()`, `chv_phy_pre_encoder_enable()`, `chv_phy_release_cl2_override()`, `chv_phy_post_pll_disable()`.
- VLV APIs: `vlv_set_phy_signal_level()`, `vlv_phy_pre_pll_enable()`, `vlv_phy_pre_encoder_enable()`, `vlv_phy_reset_lanes()`, `vlv_wait_port_ready()`.

## Control Flow

BXT/GLK PHY setup starts from a port lookup through `bxt_port_to_phy_channel()`. `bxt_dpio_phy_init()` asserts that the display power domains lock is held, powers the calibration source PHY if needed, and then calls `_bxt_dpio_phy_init()`. `_bxt_dpio_phy_init()` first skips reprogramming if the PHY is already enabled and `bxt_dpio_phy_verify_state()` succeeds. Otherwise it asserts the P-unit power-on bit, waits for the PHY power-good and reserved-bit state, programs RCOMP offsets and power gating, optionally copies the GRC calibration code from another PHY, waits any platform reset delay, and releases common reset. Uninit reverses this by asserting reset and clearing the power-on bit.

BXT signal programming clears swing calculation, writes per-lane margin/scale/deemphasis values selected through `intel_ddi_level()` and `encoder->get_buf_trans()`, validates an inconsistent scaling condition, and then restarts swing calculation via group PCS registers.

CHV pre-PLL flow powers required lanes and channels, handles the special case where pipe B needs the second common lane alive to access the PLL, asserts data lane reset, programs left/right clock distribution, and chooses the used clock channel. CHV pre-encoder flow then allows hardware FIFO reset management, programs latency optimization, computes lane stagger based on port clock, writes stagger registers, and deasserts data lane reset. CHV post-disable clears clock distribution and leaves enough lane power state to permit future channel power-up.

VLV flow is simpler: pre-PLL writes default lane reset/clock/reset values and skew fixups; pre-encoder selects the clock channel for the port and programs lane clock registers; reset writes PCS reset defaults. `vlv_wait_port_ready()` polls the appropriate DPLL or DPIO status mask per port.

## Dependencies

This file depends on register definitions from `bxt_dpio_phy_regs.h`, `vlv_dpio_phy_regs.h`, and `intel_display_regs.h`; MMIO helpers from `intel_de.h`; display type definitions from `intel_display_types.h`; DDI/DDI buffer translation helpers from `intel_ddi.h` and `intel_ddi_buf_trans.h`; DP helpers from `intel_dp.h`; power-gating helpers from `intel_display_power_well.h`; and VLV sideband DPIO access from `vlv_sideband.h`.

Runtime dependencies include `intel_de_read/write/rmw/wait*`, `vlv_dpio_get/read/write/put`, `chv_phy_powergate_ch()`, `chv_phy_powergate_lanes()`, `intel_dp_unused_lane_mask()`, and DRM warning/debug logging.

## Integration Points

The header `intel_dpio_phy.h` exports these functions to DDI, DPLL, and display modeset code. `intel_dpll.c` uses VLV/CHV mapping and DPIO access during PLL programming and clock readout. `intel_dpll_mgr.c` uses `bxt_port_to_phy_channel()` and BXT DPIO register state when implementing BXT/GLK port PLL enable/readout. Encoder enable paths call the VLV/CHV pre-PLL, pre-encoder, post-disable, and signal-level helpers as part of port training and modeset sequencing.

## Risks

- PHY power and reset ordering is hardware-sensitive. Moving waits, posting reads, reset bits, or RCOMP copy logic can cause inaccessible registers or unstable links.
- BXT PHY verification relies on `display->state.bxt_phy_grc` being populated consistently when a PHY copies calibration from another PHY.
- VLV/CHV mapping is non-intuitive because common lanes can correspond to pipes while PCS/TX lanes correspond to ports; cross-pipe/port combinations are easy to break.
- Lane-count branches determine whether PCS23 registers are touched. Incorrect lane counts can leave upper lanes stale or reset.
- Several magic constants and documented hardware workarounds have no local semantic validation, so regressions may only appear on specific platforms, ports, link rates, or pipe/port combinations.

## Test and Build Signals

Compile coverage requires the i915 display driver with the relevant platform guards and register definitions. Useful runtime signals are DRM KMS debug output, state mismatch messages from `bxt_dpio_phy_verify_state()`, timeout logs for GRC, PHY power-on, PLL/port-ready waits, and WARNs from invalid port/pipe mappings. Functional validation should include VLV, CHV, BXT, and GLK display modesets across DP/HDMI, one/two/four lane DP, pipe/port crossing on VLV/CHV, and suspend/resume or power-well transitions that re-enter PHY init/readout paths.
