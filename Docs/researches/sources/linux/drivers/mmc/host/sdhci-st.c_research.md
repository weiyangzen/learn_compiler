# Research: sources/linux/drivers/mmc/host/sdhci-st.c

## Purpose
STMicroelectronics SoC SDHCI glue for Arasan-based MMC controllers inside ST flashSS/MMCSS blocks. It configures ST-specific capability registers, delay/DLL controls, clocks, resets, UHS signaling, and sleep PM around the generic SDHCI platform helper.

## Important APIs/Data Structures
- `struct st_mmc_platform_data` stores reset control, optional interconnect clock, and optional top-level delay register mapping.
- `st_mmcss_cconfig()` programs ST MMCSS capability/configuration registers from MMC capabilities and requested max frequency.
- `st_mmcss_set_static_delay()`, `st_mmcss_set_dll()`, and `st_mmcss_lock_dll()` manage static and dynamic delay/DLL configuration.
- `sdhci_st_set_uhs_signaling()` selects SDHCI UHS mode bits, forces 1.8 V for UHS modes, and triggers DLL locking for high clocks.
- `sdhci_st_readl()` filters capability reads to clear unsupported 3.0 V signaling.
- `sdhci_st_probe()`, `sdhci_st_remove()`, `sdhci_st_suspend()`, and `sdhci_st_resume()` manage platform lifecycle.

## Control Flow
Probe obtains the main `mmc` clock, optional `icn` clock, and optional reset control, deasserts reset, initializes a platform SDHCI host, parses MMC OF data, enables clocks, maps optional `top-mmc-delay`, stores private data, runs `st_mmcss_cconfig()`, and registers the host. UHS signaling first configures static delay, selects the SDHCI mode, and for SDR50/SDR104/HS200 at clocks above 90 MHz enables DLL and waits for lock. Suspend marks retune, suspends the host, asserts reset, and disables clocks. Resume enables clocks, deasserts reset, reruns MMCSS config, and resumes the host.

## Dependencies
- Depends on `sdhci-pltfm.h`, OF, reset controller, clock, MMIO, and MMC host APIs.
- Uses device-tree compatible `st,sdhci`; `st_mmcss_cconfig()` has additional behavior when the node is compatible with `st,sdhci-stih407`.
- Uses named MMIO resource `top-mmc-delay` when available.

## Integration Points
- `sdhci_st_pdata` installs ST ops and quirks into the generic platform helper.
- MMC OF parsing supplies caps and frequency used by MMCSS configuration.
- Reset and clock framework calls bracket SDHCI registration and sleep PM.
- Capability read filtering affects what the SDHCI core and MMC core believe the hardware supports.

## Risks
- DLL lock waits up to one second and only warns on failure during UHS signaling, so high-speed instability can continue after a warning.
- MMCSS config depends on `mhost->f_max`; unexpected frequencies default the clock to 50 MHz.
- Optional `top-mmc-delay` being absent disables delay programming silently.
- Reset assertion on suspend/remove requires resume/probe to fully restore ST-specific config.

## Test/Build Signals
- Build signals include reset, clock, OF, and SDHCI platform helper availability.
- Runtime tests should confirm host version logging, correct capability exposure, MMCSS config for removable versus eMMC slots, SDR50/SDR104/HS200 timing transitions, and suspend/resume restoration.
- Warnings about DLL setup or missing clocks/resources are key diagnostics.
