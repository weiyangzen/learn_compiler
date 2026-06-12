# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc1_cfg_regs.h

## Purpose
This auto-generated header maps the full `TPC1_CFG` register space for one Goya tensor processor instance. It describes where software programs kernel tensor descriptors, thread-index bases and sizes, scalar register file values, execution flags, scratch-buffer bases, queue-manager-visible mirrored descriptors, and MBIST-related controls for TPC1.

## Important APIs/Data Structures
The register families are extensive but structured. `mmTPC1_CFG_KERNEL_TENSOR_0_*` through `KERNEL_TENSOR_7_*` define eight tensor descriptors, each with base address, padding, configuration, and five dimension size/stride/base-offset triplets. `KERNEL_KERNEL_BASE_ADDRESS_*`, `KERNEL_TID_BASE_DIM_*`, `KERNEL_TID_SIZE_DIM_*`, and `KERNEL_SRF_0`-`KERNEL_SRF_31` capture kernel code and scalar state. `KERNEL_KERNEL_CONFIG`, `KERNEL_SYNC_OBJECT_MESSAGE`, `ROUND_CSR`, `TBUF_BASE_ADDR_*`, `SEMAPHORE`, `VFLAGS`, `SFLAGS`, `LFSR_POLYNOM`, `STATUS`, `CFG_BASE_ADDRESS_HIGH`, `CFG_SUBTRACT_VALUE`, and `SM_BASE_ADDRESS_*` extend the execution context. The latter half mirrors much of that structure as `QM_TENSOR_*`, `QM_KERNEL_*`, `ARUSER`, `AWUSER`, and `FUNC_MBIST_*`.

## Control Flow
There are no functions here, but the layout implies a launch sequence. Software first fills the kernel-side tensor descriptors, code base, thread-index dimensions, and SRF entries, then writes execution/configuration registers and synchronization state. The presence of a second `QM_*` descriptor bank suggests a subsequent handoff or mirrored view for queue-manager consumption. Status, flags, semaphore, and MBIST registers are then used after or around execution for observation, synchronization, or manufacturing/debug tests.

## Dependencies
This header stands on its own as an address map but assumes companion bitfield definitions elsewhere for the non-raw registers. It also depends on queue-manager, command-queue, and MMIO code outside the listed subset to populate these addresses with meaningful launch parameters.

## Integration Points
`TPC1_CFG` is the core programming surface for issuing a TPC kernel on instance 1. It integrates with tensor metadata construction, scheduler dispatch, synchronization-object messaging, scratch-buffer allocation, and potentially test-mode flows through the MBIST region. The `QM_*` mirror shows direct coupling with the per-instance queue-manager pipeline.

## Risks
This is a wide, flat register table with heavy repetition. The main hazards are programming the wrong tensor slot, wrong dimension register, or wrong mirrored bank, and confusing `KERNEL_*` versus `QM_*` descriptors. Because the file encodes only addresses, not legal values, misuse can look syntactically correct while still producing invalid launches.

## Test/Build Signals
Build-time coverage is limited to macro use. Good local signals are the regular tensor-descriptor stride pattern across all eight slots, the complete five-dimension repetition for both `KERNEL_*` and `QM_*` banks, and the clean tail transition into `ARUSER`/`AWUSER` and MBIST controls rather than a truncated map.
