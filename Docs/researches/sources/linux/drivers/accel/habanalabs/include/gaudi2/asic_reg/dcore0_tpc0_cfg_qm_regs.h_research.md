# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_qm_regs.h

## Purpose
Defines the queue-manager-facing mirror of the TPC0 kernel-configuration bank. Its register families closely match the direct kernel descriptor, which suggests the QM path can stage equivalent launch state for queued or synchronized dispatch.

## Important APIs/Data Structures
The API is the `mmDCORE0_TPC0_CFG_QM_*` namespace. Important substructures mirror the direct kernel path: base-address registers, `TID_BASE_DIM_*` and `TID_SIZE_DIM_*` arrays, `KERNEL_CONFIG`, `KERNEL_ID`, `KERNEL_ID_INC`, the `SRF_0..31` block, and `TID_BASE_SIZE_HIGH_DIM_*` extensions. The header exports 53 address macros over the range `0x400BAE4`-`0x400BBB4`; representative entries are `mmDCORE0_TPC0_CFG_QM_KERNEL_BASE_ADDRESS_LOW`, `mmDCORE0_TPC0_CFG_QM_KERNEL_BASE_ADDRESS_HIGH`, `mmDCORE0_TPC0_CFG_QM_TID_BASE_DIM_0`, `mmDCORE0_TPC0_CFG_QM_TID_SIZE_DIM_0`, `mmDCORE0_TPC0_CFG_QM_TID_BASE_DIM_1`, `mmDCORE0_TPC0_CFG_QM_TID_SIZE_DIM_1`.

## Control Flow
The inferred flow matches the direct kernel bank: populate base address and TID geometry, load SRF state, then let the queue-manager path consume the descriptor during submission.

## Dependencies
Depends on queue-manager orchestration and on code that decides whether a launch uses the direct programming path or the QM-backed path.

## Integration Points
Integrates at the boundary between TPC0 configuration and QM submission. It pairs with the QM tensor and sync-object headers in the same register cluster.

## Risks
The mirrored layout is convenient but dangerous: software can easily program the direct bank when it meant the QM bank, or vice versa, because the names differ by only a small stem.

## Test/Build Signals
Build signal is limited to inclusion. Runtime confirmation is proper QM-submitted kernel execution after this descriptor bank is populated.
