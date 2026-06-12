# Research: sources/linux/drivers/gpu/drm/hisilicon/hibmc/dp/dp_hw.c

## Purpose
- Implements the low-level DisplayPort transmitter programming for the HiSilicon BMC DRM driver.
- Owns DP hardware initialization, stream timing programming, display enable/disable, colorbar control, HPD register setup, and link-state helpers.

## Important APIs/Data Structures
- Public entry points include `hibmc_dp_hw_init()`, `hibmc_dp_mode_set()`, `hibmc_dp_display_en()`, `hibmc_dp_set_cbar()`, `hibmc_dp_reset_link()`, `hibmc_dp_hpd_cfg()`, `hibmc_dp_enable_int()`, `hibmc_dp_disable_int()`, `hibmc_dp_check_hpd_status()`, `hibmc_dp_get_link_rate()`, and `hibmc_dp_get_lanes()`.
- Internal timing helpers `hibmc_dp_set_tu()`, `hibmc_dp_set_sst()`, and `hibmc_dp_link_cfg()` translate `struct drm_display_mode` into DP timing, MSA, TU, and sync-generation registers.
- `g_rgb_raw[]` maps colorbar patterns to 12-bit RGB channel values for the DP colorbar registers.
- The file operates through `struct hibmc_dp`, its allocated `struct hibmc_dp_dev`, and register constants from `dp_reg.h`.

## Control Flow
- `hibmc_dp_hw_init()` allocates the private DP device, initializes AUX and SerDes, seeds a 2-lane HBR3 default link, masks/clears interrupts, resets the DPTX block, writes HDCP/clock defaults, and leaves the block ready for connector setup.
- `hibmc_dp_mode_set()` runs link training if channel equalization is not already complete, disables output, and calls `hibmc_dp_link_cfg()` to program stream timing.
- `hibmc_dp_display_en()` toggles the video enable and DPTX control bit, synchronizing via `HIBMC_DP_TIMING_SYNC_CTRL` and waiting 50 ms after each transition.
- `hibmc_dp_hpd_cfg()` programs AUX pulse/timer fields, clears interrupt state, enables interrupts, and restores reset/clock/HDCP state after HPD.
- `hibmc_dp_check_hpd_status()` polls the HPD current-state field for up to 100 ms and caches the observed status.

## Dependencies
- Depends on DRM display mode objects, DP AUX helpers, `readl_poll_timeout()`, MMIO accessors, and timing delays.
- Calls into the local DP AUX, link-training, and SerDes layers through `hibmc_dp_aux_init()`, `hibmc_dp_link_training()`, and `hibmc_dp_serdes_init()`.
- Uses register definitions from `dp_reg.h` and local constants from `dp_config.h` / `dp_comm.h`.

## Integration Points
- Called by `hibmc_drm_dp.c` during connector/encoder initialization, mode enable, HPD handling, and debugfs colorbar control.
- Provides link bandwidth and lane count to DP connector mode validation.
- Shares DP interrupt status and HPD state with the PCI interrupt path in `hibmc_drm_drv.c`.

## Risks
- TU and SST math assumes valid lane count, link rate, and pixel clock; integer truncation or unexpected zero values can produce invalid stream timing.
- Link training is skipped once `channel_equalized` is true, so HPD resets must reliably clear cached status.
- `hibmc_dp_set_cbar()` indexes `g_rgb_raw[]` by pattern and relies on the debugfs/front-end validation keeping the enum in range.
- Hardware sequencing is delay-sensitive around reset, clock enable, output toggles, and HPD status polling.

## Test/Build Signals
- Build coverage should include the DP-capable hibmc configuration so all DP helper symbols resolve.
- Runtime signals include `drm_dbg_dp()` TU/SST logs, link-training failures surfaced from `hibmc_dp_mode_set()`, HPD timeout messages, and colorbar register behavior through debugfs.
