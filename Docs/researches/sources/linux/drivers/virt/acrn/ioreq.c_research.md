# Research: sources/linux/drivers/virt/acrn/ioreq.c

## Purpose
Implements ACRN HSM I/O request dispatch between the hypervisor, kernel I/O emulation clients, and the default userspace client. It owns the per-VM shared ioreq page, interrupt-driven workqueue dispatch, client registration, range matching, and request completion notification.

## Important APIs/Data Structures
Key exported/local APIs are `acrn_ioreq_init()`, `acrn_ioreq_deinit()`, `acrn_ioreq_intr_setup()`, `acrn_ioreq_intr_remove()`, `acrn_ioreq_client_create()`, `acrn_ioreq_client_destroy()`, `acrn_ioreq_range_add()`, `acrn_ioreq_range_del()`, `acrn_ioreq_client_wait()`, and `acrn_ioreq_request_clear()`. Important state lives in `struct acrn_vm`, `struct acrn_ioreq_client`, `struct acrn_ioreq_range`, and the shared `struct acrn_ioreq_buffer`/`struct acrn_io_request` page. `ioreq_wq` is an ordered high-priority workqueue driven by the ACRN interrupt handler.

## Control Flow
`acrn_ioreq_intr_setup()` registers `ioreq_intr_handler()`, which queues `ioreq_dispatcher()`. The dispatcher scans `acrn_vm_list`, checks each vCPU slot for `ACRN_IOREQ_STATE_PENDING`, handles PCI config CF8/CFC pairs inline, finds a matching ioreq client by MMIO/PIO range, marks the request processing, sets the client's bitmap bit, and wakes the client. Kernel clients run `ioreq_task()` threads that invoke the client's handler and complete the request; the default client is waited on by userspace through the shared waitqueue.

## Dependencies
Depends on Linux kthreads, workqueues, waitqueues, bitmaps, rwlocks/spinlocks, pinned user pages, and ACRN hypercalls such as `hcall_set_ioreq_buffer()` and `hcall_notify_req_finish()`. It relies on VM list state from `vm.c` and client/VM definitions in `acrn_drv.h`.

## Integration Points
`acrn_vm_create()` calls `acrn_ioreq_init()` and places the VM on `acrn_vm_list`; `acrn_vm_destroy()` calls `acrn_ioreq_deinit()`. Other ACRN components can create non-default kernel clients and add ranges so specific PIO/MMIO traffic bypasses userspace. Userspace interacts through the default client and the pinned ioreq buffer.

## Risks
Lifetime ordering is sensitive: client destruction pauses the interrupt path, drains work, removes list entries, and then resumes dispatch to avoid use-after-free. Lockless bitmap access assumes serialized request arrival and atomic set/clear. `ioreq_dispatcher()` uses `break` if a VM has no ioreq buffer, which makes VM list ordering relevant. Long-term pinned pages and direct `page_address()` use require the ioreq page to be valid lowmem kernel-addressable memory.

## Test/Build Signals
Builds as part of the ACRN driver sources when the ACRN HSM support is enabled. Useful validation signals are VM creation/destruction tests, ioreq userspace wait/complete paths, kernel-client MMIO/PIO range dispatch, PCI config CF8/CFC access behavior, and interrupt/workqueue teardown under VM reset.
