# Research: sources/linux/drivers/iommu/iommufd/eventq.c

## Purpose
This file implements IOMMUFD userspace event queues for I/O page faults and virtual IOMMU events. It creates anonymous file descriptors, supports read/poll/write behavior, tracks queued and in-flight events, and performs cleanup or auto-response during object destruction and detach.

## Important APIs and Data Structures
- `struct iommufd_eventq`: common queue state with object, file, wait queue, spinlock, and deliver list.
- Fault queue functions: `iommufd_fault_alloc()`, `iommufd_fault_iopf_handler()`, `iommufd_auto_response_faults()`, `iommufd_fault_destroy()`.
- vEVENTQ functions: `iommufd_veventq_alloc()`, `iommufd_veventq_abort()`, `iommufd_veventq_destroy()`, `iommufd_vevent_handler()` via integration.
- File operations: fault read/write, vEVENTQ read, common poll and release.
- `fault->response`: xarray mapping userspace cookies to outstanding IOPF groups.

## Control Flow
Fault allocation creates an IOMMUFD fault object, initializes the response xarray and mutex, creates an anon inode fd, returns both object ID and fd to userspace, then installs the fd. Hardware page fault groups are appended by `iommufd_fault_iopf_handler()` and wake readers. Reads move groups from the deliver list into the response xarray, copy one message per fault to userspace, and expose a cookie. Writes accept page responses, validate response codes, erase the cookie, respond to the IOPF group, and free it.

vEVENTQ allocation validates type and depth, attaches the queue to a vIOMMU under the vIOMMU queue rwsem, creates an anon inode fd, and returns object ID/fd. Event reads pop queued events, copy headers and event payloads, decrement normal event counts, and manage the synthetic lost-events header separately. Poll reports readable queues and marks fault fds writable for responses.

## Dependencies
The file depends on anon inode and fd helpers, poll infrastructure, IOMMU page fault primitives, UAPI structures from `<uapi/linux/iommufd.h>`, local `iommu-priv.h`, and IOMMUFD object/context helpers. It consumes attach handles produced in `device.c` and page-table fault setup from `hw_pagetable.c`.

## Integration Points
`hw_pagetable.c` installs `iommufd_fault_iopf_handler()` into fault-enabled domains. `device.c` calls `iommufd_auto_response_faults()` when detach or replace invalidates outstanding faults for an attach handle. `driver.c` queues vIOMMU events into vEVENTQ objects. Userspace interacts through returned file descriptors using `read`, `write`, and `poll`.

## Risks
Cookie management must be exact: if read partially fails, groups are restored and response entries erased. Destroy and detach paths must invalidate outstanding page requests to avoid hanging hardware fault handling. vEVENTQ lost-event handling uses a shared header plus temporary copies, so list and allocation error paths are delicate. File release drops object/context references; mismatched fd installation cleanup could leak references.

## Test and Build Signals
Build signals include file operation signatures and UAPI structure sizes. Runtime signals include poll readability when events are queued, fault reads returning `iommu_hwpt_pgfault` records, writes accepting only valid response codes, queued faults being invalidated on detach/destroy, vEVENTQ overflow producing lost-event notifications, and fd release dropping references.
