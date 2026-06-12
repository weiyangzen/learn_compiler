# Research: sources/linux/include/linux/hmm.h

## Purpose
This header defines the Heterogeneous Memory Management range-fault API for devices mirroring CPU virtual memory and obtaining PFN access information.

## Important APIs/Data Structures
`enum hmm_pfn_flags` defines output validity/write/error/P2PDMA/DMA-mapped flags, input fault/write requests, and map-order encoding. Helpers convert HMM PFNs to `struct page`, physical address, and map order. `struct hmm_range` describes the notifier, address range, PFN array, default flags, mask, and device-private owner. `hmm_range_fault` is the main API.

## Control Flow
A caller establishes an MMU interval notifier, initializes a range, optionally requests faults/write access through flags, calls `hmm_range_fault`, then inspects per-PFN flags under the notifier read lock.

## Dependencies
It includes `linux/mm.h` and forward-declares `mmu_interval_notifier`.

## Integration Points
GPU, RDMA, and accelerator drivers use this to mirror CPU page tables and coordinate with memory invalidation, device-private memory, and P2PDMA.

## Risks
Callers must hold the correct notifier sequence/user lock while consuming PFNs. Confusing input request flags with output flags, ignoring `HMM_PFN_ERROR`, or missing high-order mapping edges can cause invalid device access.

## Test/Build Signals
Build HMM users. Runtime tests should fault readable/writable ranges, handle invalid VMAs and poisoned pages, exercise device-private ownership, P2PDMA flags, and invalidate/retry behavior with `HMM_RANGE_DEFAULT_TIMEOUT`.
