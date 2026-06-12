# Research: sources/linux/drivers/net/wireless/ath/ath11k/ahb.h

## Purpose
`ahb.h` defines the private per-device state and constants used by the ath11k AHB platform driver. It is intentionally small: the implementation details live in `ahb.c`, while this header exposes the driver-private storage layout attached to `ath11k_base::drv_priv`.

## Important APIs and data structures
- `ATH11K_AHB_RECOVERY_TIMEOUT` sets the timeout used while removing a device during recovery.
- `ATH11K_AHB_SMP2P_SMEM_MSG`, `ATH11K_AHB_SMP2P_SMEM_SEQ_NO`, and `ATH11K_AHB_SMP2P_SMEM_VALUE_MASK` describe the packed SMP2P SMEM word used for power-save enter/exit signaling.
- `enum ath11k_ahb_smp2p_msg_id` defines `ATH11K_AHB_POWER_SAVE_ENTER` and `ATH11K_AHB_POWER_SAVE_EXIT`.
- `struct ath11k_ahb` stores the target `rproc`, optional fixed firmware/MSA mapping state, IOMMU domain, CE/MSA physical ranges, TrustZone fallback flag, and SMP2P state handle/bit/sequence.
- `ath11k_ahb_priv()` casts `ath11k_base::drv_priv` to `struct ath11k_ahb`.

## Control flow
The header itself has no runtime flow, but its fields are initialized and consumed by `ahb.c`. Probe allocates `ath11k_base` with enough private space for `struct ath11k_ahb`; resource setup fills `fw` and `smp2p_info`; power management uses `smp2p_info.seq_no` to encode suspend/resume messages; remove paths release the associated resources.

## Dependencies
It includes `core.h`, which provides `struct ath11k_base` and pulls in broad ath11k state. The declared fields depend on Linux `remoteproc`, IOMMU, DMA address types, devices, and Qualcomm SMEM state types, with the concrete headers supplied by users such as `ahb.c`.

## Integration points
The header is the bridge between generic ath11k core allocation and AHB-specific private state. `ath11k_core_alloc(..., sizeof(struct ath11k_ahb), ATH11K_BUS_AHB)` reserves the memory that `ath11k_ahb_priv()` later accesses. The `fw` substructure integrates with fixed firmware memory setup, while `smp2p_info` integrates with WoW suspend/resume for hardware that advertises `smp2p_wow_exit`.

## Risks
Because this private state is accessed by casting `drv_priv`, allocation size and bus-specific use must stay aligned. SMP2P message fields are bit-packed; changing masks or sequence width can break firmware communication. The firmware resource fields mix physical addresses, sizes, IOMMU domains, and platform devices, so teardown code must check `fixed_fw_mem` and `use_tz` consistently.

## Test/build signals
Compilation of `ahb.c` is the primary build signal. Runtime validation comes from successful AHB probe, fixed-memory firmware boot on platforms that need MSA/CE reserved regions, and suspend/resume power-save signaling on `smp2p_wow_exit` hardware.
