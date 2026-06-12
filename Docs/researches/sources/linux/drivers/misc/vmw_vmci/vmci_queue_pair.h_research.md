# Research: sources/linux/drivers/misc/vmw_vmci/vmci_queue_pair.h

## Purpose
`vmci_queue_pair.h` declares internal VMCI queue-pair structures and broker/guest/client allocation APIs. It also defines ioctl payload structures for queue-pair operations exposed through the host personality.

## Important APIs/Data Structures
- `vmci_event_release_cb` is a callback used to wake clients when queue-pair readiness changes.
- `struct ppn_set` stores guest queue page frame numbers for produce and consume queues.
- `struct vmci_qp_alloc_info`, `struct vmci_qp_set_va_info`, `struct vmci_qp_page_file_info`, and `struct vmci_qp_dtch_info` are ioctl-facing queue-pair structures.
- `struct vmci_qp_page_store` describes backing memory references and page count.
- `struct vmci_queue` holds queue headers, saved headers, and OS-specific queue backing.
- `VMCI_QP_PAGESTORE_IS_WELLFORMED()` validates minimum page-store length.
- Declarations cover broker allocation/page-store/detach/map/unmap, guest endpoint exit, and low-level queue-pair allocation.

## Control Flow
The header defines the ABI shape for queue-pair host ioctls and the internal contracts between host ioctl code, broker code, and client allocation code. Compatibility comments explain why older and newer VMX versions pass different structures and page backing information.

## Dependencies
It includes VMCI public definitions/types and `vmci_context.h`, because broker operations are context-owned. The implementation further depends on resource, datagram, driver, event, and route modules.

## Integration Points
- `vmci_host.c` copies the ioctl structures from userspace and calls broker APIs.
- `vmci_queue_pair.c` implements all declarations.
- `vmci_context.c` uses broker detach and queue-pair handle tracking.
- VMCI clients use `vmci_qp_alloc()` and public queue-pair APIs from VMCI API headers.

## Risks
- The ioctl structures are ABI-sensitive and contain compatibility fields such as `version`; layout changes can break VMX users.
- `struct vmci_queue` exposes header pointers shared with queue manipulation code; callers must not mutate internals outside the queue-pair implementation.
- Page-store validation is minimal (`len >= 2`); deeper validation is performed during mapping/pinning.

## Test/Build Signals
- Build catches declaration mismatch with host ioctl and queue-pair implementation.
- Compatibility tests should cover pre-HostQP, HostQP, and NOVMVM queue-pair ioctl layouts.
