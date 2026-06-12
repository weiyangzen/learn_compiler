# Research: sources/linux/drivers/ufs/host/ufs-hisi.h

## Purpose
This header defines HiSilicon UFS sysctrl registers, bit masks, host-controller vendor offsets, capability flags, private host state, and sysctrl MMIO access macros used by `ufs-hisi.c`.

## Important APIs/Data Structures
`struct ufs_hisi_host` stores the UFSHCD pointer, sysctrl base, reset control, capability bits, and `in_suspend` flag. Register macros cover power, isolation, clock, reset, device reset, HCLKDIV, and auto-hibern8 masks. `ufs_sys_ctrl_writel/readl/set_bits/clr_bits` wrap raw MMIO access to the sysctrl block.

## Control Flow
The header has no independent execution, but its macros define the read-modify-write operations used during clock init, SoC init, link startup, suspend, and resume. Capability flags gate HI3670 10 nm PHY-specific programming.

## Dependencies
The header expects Linux MMIO helpers and reset-control types through including C files. It relies on `struct ufs_hba` and UFSHCD constants being available in users.

## Integration Points
`ufs-hisi.c` includes it as the local hardware contract. The sysctrl macros are used for every wrapper-level power and clock transition, while `UFS_HISI_CAP_PHY10nm` bridges SoC-specific init and link/power programming paths.

## Risks
Read-modify-write macros are simple and provide no locking; callers must ensure serialized access. Incorrect bit masks can affect isolation, reset, or reference clocks. Register resource mapping must correspond to the offsets defined here.

## Test/Build Signals
Compile coverage comes from `ufs-hisi.c`. Runtime validation appears as successful sysctrl writes during init, stable link startup, and correct ref-clock disable/enable during suspend/resume.
