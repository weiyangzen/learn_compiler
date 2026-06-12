# Research: sources/linux/drivers/mmc/core/sd_uhs2.c

## Purpose
`sd_uhs2.c` implements SD UHS-II card attach and lifecycle support. It powers the UHS-II PHY, performs UHS-II device initialization/enumeration/configuration, then runs a legacy SD-TRAN initialization so existing SD commands and block paths can operate over UHS-II transport.

## Important APIs/data structures
Public entry points are `mmc_attach_sd_uhs2()` and `mmc_uhs2_prepare_cmd()`. Internal helpers include `sd_uhs2_power_up()`, `sd_uhs2_phy_init()`, `sd_uhs2_dev_init()`, `sd_uhs2_enum()`, `sd_uhs2_config_read()`, `sd_uhs2_config_write()`, `sd_uhs2_go_dormant_state()`, `sd_uhs2_init_card()`, and `sd_uhs2_legacy_init()`. It populates `card->uhs2_config` and `host->uhs2_caps`, and uses `struct uhs2_command` embedded in `struct mmc_command`/`struct mmc_request`.

## Control flow
`mmc_attach_sd_uhs2()` requires `MMC_CAP2_SD_UHS2`, powers off legacy SD, then tries 52 MHz and 26 MHz initialization. `sd_uhs2_attach()` powers up, initializes PHY, creates/configures the UHS-II card, performs SD legacy initialization, attaches `sd_uhs2_ops`, and adds the card. Configuration reads card capability registers, writes negotiated generic/PHY/link settings, optionally transitions through dormant state for speed range changes, and sets `host->uhs2_sd_tran`. Suspend/resume and reset power-cycle or reinitialize the UHS-II path.

## Dependencies
The file depends on host `uhs2_control()` operations, UHS-II constants from `<linux/mmc/sd_uhs2.h>`, SD core helpers from `sd.h`, SD command helpers from `sd_ops.h`, and standard MMC bus/card power management.

## Integration points
It registers `sd_uhs2_ops` as an MMC bus and reuses `sd_type` for device typing. `mmc_uhs2_prepare_cmd()` integrates with request submission by constructing UHS-II CCMD/DCMD packet metadata, setting APP and half-duplex bits as needed.

## Risks
The sequence is timing-sensitive and depends heavily on host-controller callbacks. Error paths must detach buses, remove cards, and power off consistently. The source includes a suspicious extra closing brace after the high-power CMD6 block in `sd_uhs2_legacy_init()`, which is a strong build-risk signal. UHS-II support currently assumes point-to-point enumeration and limited lane-mode choices.

## Test/build signals
Build with UHS-II-capable SDHCI options enabled and watch for syntax or prototype failures. Runtime signals include successful UHS-II attach at 52/26 MHz, correct config-complete polling, card add logs, legacy CID/CSD/SCR reads over SD-TRAN, suspend/resume recovery, and request traces showing populated UHS-II packets.
