# Research: sources/linux/drivers/ufs/host/ufs-exynos.c

## Purpose
This is the Samsung/Google/Tesla Exynos-family UFS host variant driver. It supplies vendor register programming, PHY timing/capability configuration, power-mode negotiation, hibern8 handling, inline encryption PRDT support, multi-host virtual-host support, and SoC-specific operations for Exynos7, ExynosAuto, FSD, and GS101.

## Important APIs/Data Structures
The driver centers on `struct exynos_ufs` from `ufs-exynos.h`, per-SoC `struct exynos_ufs_drv_data`, and `struct exynos_ufs_uic_attr` timing tables. Main variant callbacks are in `ufs_hba_exynos_ops`: `.init`, `.exit`, `.hce_enable_notify`, `.link_startup_notify`, `.negotiate_pwr_mode`, `.pwr_change_notify`, `.setup_clocks`, `.setup_xfer_req`, `.setup_task_mgmt`, `.hibern8_notify`, `.suspend`, `.resume`, and `.fill_crypto_prdt`. A smaller `ufs_hba_exynosauto_vh_ops` handles virtual-host mode.

## Control Flow
Probe selects vops from OF match data and calls `ufshcd_pltfrm_init()`. Init maps `vs_hci`, `unipro`, and `ufsp`, parses DT/sysreg coherency data, gets `ufs-phy`, initializes private state and FMP crypto, runs SoC-specific init, reads clocks, derives PHY timing, configures SMU/protector state, and sets DMA alignment. HCE PRE_CHANGE sets segment size, optionally runs SoC pre-hook, resets HCI/link/UniPro, and toggles device reset; POST_CHANGE calculates PWM dividers, enables automatic clock control, and runs post-hook. Link startup PRE_CHANGE configures fatal-error interrupts, UniPro clock dividers, clocks, UniPro/M-PHY attributes, and SoC pre-link hooks; POST_CHANGE establishes connection, configures PRDT sizes/nexus type/bursts/timers, handles hibern8 timing, calibrates PHY, and runs SoC post-link hooks. Power changes configure sync masks, PHY calibration, timeout MIBs, and log the resulting mode.

## Dependencies
Dependencies include generic UFSHCD platform APIs, Linux PHY framework, clocks, syscon/regmap, OF named resources, SMCCC for secure FMP/SMU operations, crypto configuration when `CONFIG_SCSI_UFS_CRYPTO` is enabled, and Exynos-specific MIB/register definitions from `ufs-exynos.h`.

## Integration Points
The OF table maps `google,gs101-ufs`, `samsung,exynos7-ufs`, `samsung,exynosautov9-ufs`, `samsung,exynosautov9-ufs-vh`, and `tesla,fsd-ufs` to different quirk/option/hook tables. UFSHCD calls the variant ops throughout host enable, link startup, PM, crypto PRDT filling, and request/task setup.

## Risks
The driver relies on many vendor magic values and per-SoC option flags; wrong match data can break link startup or PM. Resource names are mandatory in normal mode. Hibern8 timing and software timer options are subtle. FMP is nonstandard crypto plumbing that changes PRDT layout and DMA alignment. Virtual-host mode waits for a physical-host mailbox protocol that is only minimally implemented.

## Test/Build Signals
Build with `CONFIG_SCSI_UFS_EXYNOS`, with and without `CONFIG_SCSI_UFS_CRYPTO`. Runtime signals include successful mapping of named resources, PHY init/power-on, no HCE/link-startup errors, logged power-mode transitions, stable suspend/resume, and correct inline-crypto operation when enabled.
