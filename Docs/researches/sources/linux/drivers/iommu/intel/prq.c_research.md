# Research: sources/linux/drivers/iommu/intel/prq.c

## Purpose
Handles Intel VT-d Page Request Queue (PRQ) support for PCI PRI/SVA page faults, including queue allocation, threaded IRQ processing, generic IOPF reporting, page responses, overflow cleanup, and PASID drain during teardown.

## Important APIs/Data Structures
Defines hardware `struct page_req_dsc`. Public functions are `intel_iommu_enable_prq()`, `intel_iommu_finish_prq()`, `intel_iommu_page_response()`, and `intel_iommu_drain_pasid_prq()`. Local helpers include `prq_event_thread()`, `intel_prq_report()`, `handle_bad_prq_event()`, `prq_to_iommu_prot()`, and `is_canonical_address()`.

## Control Flow
Enable allocates a PRQ ring, hardware IRQ, generic IOPF queue, and threaded IRQ, then initializes PRQ registers. The IRQ thread clears pending status, walks descriptors between head and tail, rejects malformed requests, drops stop markers, looks up the requester device under `iopf_lock`, reports valid faults via `iommu_report_device_fault()`, traces the descriptor, advances the hardware head, handles overflow by discarding partial generic IOPF groups, and completes waiters. Page responses build a QI page group response descriptor. PASID drain waits for matching PRQ descriptors to be consumed, flushes the generic device queue, then performs hardware drain descriptors until PRQ overflow response state clears.

## Dependencies
Depends on Intel IOMMU MMIO registers, queued invalidation descriptor helpers, PCI ATS/PRI state, generic IOPF queue APIs from `io-pgfault.c`, PASID constants from `pasid.h`, page allocation from `iommu-pages.h`, and tracepoints from `trace.h`.

## Integration Points
PRQ is the Intel low-level producer for generic IOMMU page faults. SVA and nested domains receive faults through `iommu_report_device_fault()`, while responses come back through `intel_iommu_page_response()`.

## Risks
Queue head/tail and overflow handling must avoid losing grouped requests. Canonical address and unsupported permission combinations must be rejected with hardware responses where required. PASID teardown depends on drivers having stopped DMA before drain. Device lookup under `iopf_lock` must match requester IDs exactly.

## Test/Build Signals
Runtime signals include successful PRQ IRQ registration, page-fault delivery to SVA/nested domains, tracepoint `prq_report`, page response QI descriptors, and clean teardown with `intel_iommu_finish_prq()`.
