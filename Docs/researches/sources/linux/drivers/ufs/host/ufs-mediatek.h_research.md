# Research: sources/linux/drivers/ufs/host/ufs-mediatek.h

## Purpose
This header defines MediaTek UFS host private registers, feature bits, link/controller state values, capability flags, private state structures, MCQ constants, ref-clock timing constants, and known UFSHCI IP version IDs.

## Important APIs/Data Structures
Key structures are `struct ufs_mtk_crypt_cfg`, `struct ufs_mtk_clk`, `struct ufs_mtk_hw_ver`, `struct ufs_mtk_mcq_intr_info`, and `struct ufs_mtk_host`. `enum ufs_mtk_host_caps` encodes optional behavior such as crypto boost, VA09 control, broken VCC, FASTAUTO PMC, TX skew fix, MCQ disable, RTFF MTCMOS, and broken RTC. Register macros cover ref-clock control, debug selection, IP version, reject monitor, MPHY control, and MCQ SQ/CQ blocks.

## Control Flow
The header has no executable control flow, but its flags and constants drive nearly every branch in `ufs-mediatek.c`: capability helpers test `host->caps`, IP-version comparisons select fixes, MCQ constants configure queue base/stride/interrupts, and ref-clock constants bound polling behavior.

## Dependencies
It depends mainly on Linux bit operations and types supplied by including C files for regulators, clocks, resets, PHYs, and UFSHCD structures.

## Integration Points
`ufs-mediatek.c` includes this header as its hardware and private-state contract. Device-tree capability properties are converted into `enum ufs_mtk_host_caps` bits defined here. UFSHCD MCQ callbacks consume register offsets and maximum queue constants from this header.

## Risks
IP version constants and capability bits are easy to misuse because they encode platform policy as numeric values. Register offsets are not type-checked. `UFSHCD_MAX_Q_NR` fixes the MediaTek MCQ IRQ array size at eight queues, so future hardware with different queue counts needs coordinated changes.

## Test/Build Signals
Compile coverage comes through `ufs-mediatek.c`. Runtime validation includes correct IP-version logging, MCQ register programming at the defined offsets, ref-clock request/ack timing within the defined timeout, and feature branches matching the platform’s DT capabilities.
