# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_cfg_regs.h

## Purpose
This header assigns MMIO offsets for the `TPC0_CFG` block, the configuration interface for one tensor processor core on Goya. It exposes the address space used to describe kernel operands, scalar state, thread geometry, queue-manager shadow state, synchronization messages, access attributes, and memory self-test controls.

## Important APIs/Data Structures
The `mmTPC0_CFG_*` namespace is heavily structured. There are eight `KERNEL_TENSOR_n` descriptor groups and eight `QM_TENSOR_n` descriptor groups, each with base address, padding, config, and five dimension triplets of size/stride/base offset. Additional families include kernel and queue-manager TID base/size dimensions, `KERNEL_SRF_0..31` and `QM_SRF_0..31`, kernel base address and config registers, a queue-manager sync-object message register, `ARUSER` and `AWUSER` attribute words, execute/command/status related registers near the beginning of the file, and a `FUNC_MBIST_*` region for local memory tests.

## Control Flow
The layout implies a full TPC launch sequence. Runtime code or firmware first loads tensor descriptors, scalar registers, thread-index geometry, and kernel base/config values; then command or execute registers arm the core; finally status and synchronization registers are used to observe completion or coordinate with the scheduler. The queue-manager mirror registers suggest that part of this state is duplicated for orchestration outside the TPC datapath.

## Dependencies
Field semantics depend on `tpc0_cfg_masks.h`. Functional dependency extends to the compiler/runtime that produces tensor metadata, the scheduler or queue manager that dispatches kernels, the MMU that interprets `ARUSER`/`AWUSER` attributes, and any completion logic that consumes sync-object writes.

## Integration Points
This header is the clearest handoff point between compiled kernel metadata and device execution. Tensor descriptors integrate with allocator and DMA code, TID and SRF registers integrate with kernel launch configuration, queue-manager mirrors integrate with scheduling firmware, and MBIST registers integrate with manufacturing tests or deep hardware diagnostics.

## Risks
The register bank is large enough that indexing bugs are a realistic operational risk, especially when software populates tensor or SRF arrays programmatically. Another risk is divergence between the `KERNEL_*` and `QM_*` copies of configuration state, which could cause the scheduler and the execution core to disagree about the active kernel layout. Access-attribute or sync-object misconfiguration can also produce failures outside the TPC block itself, making root cause harder to isolate.

## Test/Build Signals
Build-time signal is that all generated register symbols resolve in the launch and debug code. Runtime validation would include successful kernel execution with correctly interpreted tensor descriptors, consistent state between kernel-side and queue-manager-side mirrors, expected completion signaling through sync-object messages, and MBIST results that agree with separate memory-health checks.
