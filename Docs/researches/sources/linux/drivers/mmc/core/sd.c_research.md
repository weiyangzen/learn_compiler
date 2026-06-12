# Research: sources/linux/drivers/mmc/core/sd.c

## Purpose
`sd.c` implements the core attach, initialization, runtime power, suspend/resume, removal, and sysfs exposure path for legacy SD memory cards. It decodes SD identification registers, negotiates voltage and bus modes, enables high-speed/UHS-I modes, reads SD extension registers, and wires the resulting card into `mmc_bus_ops`.

## Important APIs/data structures
The exported/internal entry points are `mmc_attach_sd()`, `mmc_sd_get_cid()`, `mmc_sd_get_csd()`, `mmc_decode_cid()`, `mmc_decode_scr()`, `mmc_sd_setup_card()`, `mmc_sd_get_ro()`, `mmc_sd_get_max_clock()`, and `mmc_sd_switch_hs()`. The file fills `struct mmc_card` fields including `raw_cid`, `raw_csd`, `raw_scr`, `raw_ssr`, `cid`, `csd`, `scr`, `ssr`, `sw_caps`, `ext_power`, `ext_perf`, erase settings, read-only state, and cache state. `struct sd_busy_data` carries card/buffer state while polling extension-register operations.

## Control flow
`mmc_attach_sd()` probes OCR with ACMD41, selects a voltage, attaches `mmc_sd_ops`, calls `mmc_sd_init_card()`, then adds the card device. `mmc_sd_init_card()` obtains CID/RCA/CSD, selects the card, applies quirks, calls `mmc_sd_setup_card()`, chooses UHS-I or high-speed/default timing, reads extension registers, enables cache/CQE where possible, and assigns `host->card`. Power management flows through `_mmc_sd_suspend()`, `_mmc_sd_resume()`, runtime suspend/resume, and `mmc_sd_hw_reset()`.

## Dependencies
The file depends on the MMC core helpers in the included local headers, SD command helpers from `sd_ops.h`, card/host/bus abstractions, quirks, sysfs, runtime PM, scatterlist/data-transfer helpers, and host callbacks such as `get_ro`, `init_card`, `prepare_sd_hs_tuning`, `execute_sd_hs_tuning`, and CQE operations.

## Integration points
It exposes `sd_type` and sysfs attributes for card identity/status. It installs `mmc_sd_ops` as the bus operations for SD cards. It uses `mmc_sd_fixups`, host voltage switching, retuning, cache flush hooks, CQE enablement, and card add/remove infrastructure.

## Risks
Initialization is highly stateful: voltage switching retry paths, UHS-I tuning, extension register parsing, and cache enablement can leave the card/host partially configured on errors. The source also shows suspicious duplicate code in `mmc_decode_scr()` where `scr->cmds` is assigned twice under `sda_spec4`; this may be harmless but should be checked during build/review. Host capability mismatches, inaccurate OCR bits, or broken card quirks are central failure modes.

## Test/build signals
Useful signals are successful compilation of `drivers/mmc/core/sd.o`, boot logs without "error whilst initialising SD card", sysfs attributes under the card device, successful high-speed/UHS negotiation, cache flush on shutdown/suspend, and card-detect removal/reinsert tests. Compile coverage should include UHS, SPI, non-UHS, runtime PM, CQE, and SDUC-capacity paths.
