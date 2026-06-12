# Research: sources/linux/drivers/ufs/host/ufs-mediatek.c

## Purpose
This is the MediaTek UFS host variant driver. It implements platform initialization, PHY/ref-clock/reset handling, secure firmware calls, crypto boost, voltage quirks, clock scaling, link and power-mode sequencing, MCQ interrupt/resource support, event tracing, and system/runtime PM.

## Important APIs/Data Structures
The core private state is `struct ufs_mtk_host` from `ufs-mediatek.h`. `ufs_hba_mtk_vops` is the integration surface for UFSHCD and includes init, HCI-version, clock, HCE, link-startup, power-change, quirk, PM, debug, reset, event, clock-scaling, and MCQ callbacks. `ufs_mtk_dev_fixups` applies device quirks. `ufs_mtk_mcq_intr_info` records per-queue IRQs. The driver also uses MediaTek SiP macros from `ufs-mediatek-sip.h` and tracepoints from `ufs-mediatek-trace.h`.

## Control Flow
Probe first tries to link against a reset supplier and power a PHY parent device, then calls `ufshcd_pltfrm_init()`. Init allocates host state, reads DT capability properties, initializes MCQ IRQ metadata, binds/powers MPHY, gets reset controls, backs up MPHY settings if resettable, enables UFSHCD capabilities, sets quirks and autosuspend delay, initializes private clocks, powers PHY, sets clocks on, and records IP version. HCE PRE_CHANGE resets hardware and may enable crypto; POST_CHANGE initializes controller version and AH8/MCQ options. Link startup disables UniPro low-power mode, disables TX LCC/deep-stall, applies IP fixes, then enables UniPro clock gating after link. Power-change disables auto-hibern8, handles optional FASTAUTO transition, adapt settings, and restores AHIT. Suspend/resume coordinate link LPM/HPM, MPHY power, SRAM, VCCQ/VSx low-power modes, MTCMOS, and clock scaling. MCQ setup maps queue registers, requests per-queue IRQs, handles CQ interrupts, and sets IRQ affinity.

## Dependencies
The driver depends on OF platform data, PHY framework, reset controls, regulators, clocks, ARM SMCCC, UFSHCD platform/core APIs, UniPro MIBs, block multiqueue structures, runtime PM, and MediaTek secure firmware support.

## Integration Points
It is selected by `CONFIG_SCSI_UFS_MEDIATEK`, matches `mediatek,mt8183-ufshci` and `mediatek,mt8195-ufshci`, and integrates with UFSHCD entirely through `ufs_hba_mtk_vops`. It also links to PHY and reset supplier devices through device tree and device links.

## Risks
The driver has many hardware/firmware contracts expressed as DT boolean properties; wrong properties can enable risky paths such as broken VCC handling, MCQ disablement, or RTFF MTCMOS. Many secure calls depend on firmware ABI. Clock scaling removes private source clocks from the UFS clock list, so list handling must stay correct. Suspend/resume intentionally returns success after recovery attempts in some failure cases to avoid I/O hangs. MCQ IRQ affinity forces CPU0 queues to CPU3, which is platform-policy sensitive.

## Test/Build Signals
Build with `CONFIG_SCSI_UFS_MEDIATEK`. Runtime signals include successful PHY bind, reset acquisition or tolerated absence, capability log, clock list discovery, no `Phy init`/ref-clock timeout failures, stable link startup, `ufs_mtk` trace events, MCQ queues operational when IRQs are present, and successful runtime/system suspend-resume with device regulators returning from LPM.
