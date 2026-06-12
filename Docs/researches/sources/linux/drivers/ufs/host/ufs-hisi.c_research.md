# Research: sources/linux/drivers/ufs/host/ufs-hisi.c

## Purpose
This is the HiSilicon Hixxxx UFS platform variant driver for HI3660 and HI3670. It powers and clocks the SoC wrapper, performs vendor-specific UniPro/MPHY programming, negotiates power mode, and manages suspend/resume reference-clock behavior.

## Important APIs/Data Structures
`struct ufs_hisi_host` is allocated by `ufs_hisi_init_common()` and stores `ufs_hba`, sysctrl MMIO, reset control, capability bits, and suspend state. Variant ops for `hi3660` and `hi3670` provide `.init`, `.link_startup_notify`, `.negotiate_pwr_mode`, `.pwr_change_notify`, `.suspend`, and `.resume`. `UFS_HISI_CAP_PHY10nm` enables HI3670-specific programming.

## Control Flow
Probe matches OF data and calls `ufshcd_pltfrm_init()`. Common init allocates host state, obtains reset control `rst`, sets runtime/system PM levels, and maps sysctrl resource 1. HI3660/HI3670 init then initializes reference clocks and SoC wrapper power/reset; HI3670 sets the 10 nm PHY cap. Link startup PRE_CHANGE writes a long sequence of vendor DME attributes, checks both TX lanes reach hibern8, programs HCLKDIV for non-10 nm PHY, disables auto-hibern8, disables TX LCC, and closes `VS_Mk2ExtnSupport`; POST_CHANGE tunes DL thresholds and clears clock-gate bypass. Power-change PRE_CHANGE writes timeout/user-data and PHY timing MIBs. Suspend disables ref clock after system suspend; resume restores the override and ref clock.

## Dependencies
The driver depends on UFS platform probing, reset framework, sysctrl MMIO resource 1, OF match data, UFSHCD DME/MMIO helpers, and device quirks such as `UFS_DEVICE_QUIRK_HOST_VS_DEBUGSAVECONFIGTIME`.

## Integration Points
It is selected by `CONFIG_SCSI_UFS_HISI`, matches `hisilicon,hi3660-ufs` and `hisilicon,hi3670-ufs`, and uses generic UFSHCD PM wrappers with a custom `.prepare` that differentiates runtime and system suspend.

## Risks
Many DME writes ignore return values, so partial programming can proceed until later failure. The hibern8 check requires both lanes to report hibern8 and can fail on single-lane or read-error scenarios. Sysctrl register sequencing is tightly coupled to hardware reset/power domains. The code logs a typoed warning string but behavior is unaffected.

## Test/Build Signals
Build with `CONFIG_SCSI_UFS_HISI`. Runtime signals include sysctrl resource mapping, reset control acquisition, no hibern8 check errors during link startup, successful power-mode negotiation, and system suspend/resume preserving reference-clock state.
