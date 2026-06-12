# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_qm_arc_aux_regs.h

## Purpose
Defines the ARC auxiliary register space attached to the TPC0 queue manager. The map spans ARC run or halt control, reset-vector programming, memory-window definitions for SRAM, PCIe, CFG, and HBM, DCCM queue descriptors, software interrupts, scratchpads, context IDs, and specialized ordering or address-forking controls.

## Important APIs/Data Structures
The API is the large `mmDCORE0_TPC0_QM_ARC_AUX_*` bank. Important substructures include `RUN_HALT_REQ` and `RUN_HALT_ACK`, `RST_VEC_ADDR`, memory-map registers for SRAM or HBM, repeated `DCCM_QUEUE_*` arrays, `SW_INTR_*`, `CONTEXT_ID_*`, `SCRATCHPAD_*`, and the late-map ordering or fork-control registers. The header exports 284 address macros over the range `0x4008100`-`0x4008920`; representative entries are `mmDCORE0_TPC0_QM_ARC_AUX_RUN_HALT_REQ`, `mmDCORE0_TPC0_QM_ARC_AUX_RUN_HALT_ACK`, `mmDCORE0_TPC0_QM_ARC_AUX_RST_VEC_ADDR`, `mmDCORE0_TPC0_QM_ARC_AUX_DBG_MODE`, `mmDCORE0_TPC0_QM_ARC_AUX_CLUSTER_NUM`, `mmDCORE0_TPC0_QM_ARC_AUX_ARC_NUM`.

## Control Flow
The likely bring-up flow is to reset or halt the ARC, program its reset vector and memory windows, initialize DCCM queues and context state, then interact through interrupts or scratchpads while firmware runs.

## Dependencies
Depends on ARC firmware conventions, queue-manager code, and hardware-specific meaning for the many mapping and fork-control registers that are only named here, not explained.

## Integration Points
Integrates at the firmware boundary of the TPC0 QM block. Boot or runtime code likely uses it to bootstrap and coordinate the ARC microcontroller that manages queued work.

## Risks
This is a high-risk block because it mixes reset, memory mapping, queue descriptors, and interrupt plumbing. Small mistakes can prevent ARC firmware boot or corrupt queue state.

## Test/Build Signals
Build signal is only inclusion. Meaningful runtime signals include expected halt or ack transitions, successful ARC firmware start, and healthy queue behavior after initialization.
