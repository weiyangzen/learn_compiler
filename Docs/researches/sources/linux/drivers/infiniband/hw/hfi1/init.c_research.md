# Research: sources/linux/drivers/infiniband/hw/hfi1/init.c

## Purpose

`init.c` owns HFI1 module initialization, PCI probe/remove/shutdown, core device allocation, receive-context allocation, workqueue setup, chip initialization/reinitialization, user-visible event/status memory allocation, and final teardown. It is the lifecycle coordinator that connects PCI, RDMA core registration, char devices, SDMA, firmware/chip setup, receive buffers, and link bring-up.

## Important APIs and Data Structures

- Module parameters include `num_user_contexts`, `krcvqs`, `rcvarr_split`, `eager_buffer_size`, `rcvhdrcnt`, `hdrq_entsize`, and `user_credit_return_threshold`.
- `hfi1_dev_table` is an xarray mapping unit numbers to `hfi1_devdata`.
- Context APIs implemented here include `hfi1_create_kctxts()`, `hfi1_create_ctxtdata()`, `hfi1_free_ctxt()`, `hfi1_rcd_get()`, `hfi1_rcd_put()`, `hfi1_rcd_get_by_index()`, `hfi1_rcd_get_by_index_safe()`, `hfi1_create_rcvhdrq()`, and `hfi1_setup_eagerbufs()`.
- Device APIs include `hfi1_init()`, `hfi1_lookup()`, `hfi1_init_pportdata()`, `hfi1_free_ctxtdata()`, `hfi1_free_devdata()`, and `hfi1_disable_after_error()`.
- PCI glue is `hfi1_pci_tbl`, `hfi1_pci_driver`, `init_one()`, `remove_one()`, and `shutdown_one()`.

## Control Flow

Module load runs `hfi1_mod_init()`: initializes device/affinity subsystems, sanitizes global parameters, initializes OPFN/debug state, and registers the PCI driver. Module unload unregisters the PCI driver, destroys OPFN/affinity/debug state, disposes cached firmware, and cleans device infrastructure.

Probe enters `init_one()`. It locks capability parameters, validates the PCI ID, allocates `hfi1_devdata` through the RDMA verbs allocator, validates receive header/eager parameters, initializes PCI, performs device-specific `hfi1_init_dd()`, creates per-port workqueues, calls `hfi1_init(dd, 0)`, registers with the IB core, creates debugfs and `/dev/hfi1_<unit>`, and starts SDMA. If any post-init step fails, it unwinds interrupts, timers, workqueues, char devices, IB registration, PCI/DD state, and allocated device data.

`hfi1_init()` sets send-path function pointers, initializes drop behavior, clears link-up state, runs load-time or reset-time initialization, creates kernel receive queues/eager buffers/expected receive state, allocates user event/status pages, configures MTU/status pointers, enables kernel contexts and PIO send, enables general interrupts and QSFP interrupts, and attempts SerDes bring-up.

Context creation first allocates the `dd->rcd` array and static kernel contexts with `hfi1_create_kctxts()`. `hfi1_create_ctxtdata()` allocates a context, assigns a free index under `dd->uctxt_lock`, initializes receive/TID queues and handlers, computes RcvArray group placement, sizes eager and expected TID regions, allocates eager bookkeeping arrays, and initializes kernel-only stats/generations. Reference counting uses `kref`; `hfi1_rcd_free()` removes the context from `dd->rcd` under lock and frees context data.

Remove runs `remove_one()`: closes debugfs/char devices, waits for user clients via `user_refcount` and `user_comp`, unregisters IB, frees netdev receive data, shuts down hardware, destroys workqueues/timers, flushes shared work, and calls `postinit_cleanup()`. `shutdown_device()` masks interrupts, disables receive contexts, flushes/disables send contexts, quiets SerDes, flushes workqueues, and exits SDMA without freeing all structures.

## Dependencies

This file depends on Linux PCI/module/xarray/workqueue/hrtimer/vmalloc/DMA APIs and RDMA rvt allocation/registration. Local dependencies include `hfi.h`, `device.h`, `common.h`, `trace.h`, `mad.h`, `sdma.h`, `debugfs.h`, `verbs.h`, `aspm.h`, `affinity.h`, `exp_rcv.h`, and `netdev.h`. It calls into PCIe, chip, link, receive, PIO, SDMA, debugfs, verbs, affinity, expected receive, and char-device subsystems.

## Integration Points

- `file_ops.c` dynamically allocates user contexts using `hfi1_create_ctxtdata()`, frees them with `hfi1_free_ctxt()`, and maps event/status pages allocated here.
- `hfi.h` exposes the prototypes and structures implemented/allocated here.
- `intr.c` and link work items rely on workqueues and port state initialized by `hfi1_init_pportdata()`.
- Firmware/chip-specific setup happens before or inside `hfi1_init_dd()`/`hfi1_init()`, while SerDes bring-up and interrupt enabling happen late in `hfi1_init()`.
- RDMA core registration and `/dev` creation happen in probe after core chip initialization, allowing diagnostics even when hardware init partially fails.

## Risks

- Probe error unwinding spans many subsystems. The order must avoid live interrupts/work items referencing freed contexts, workqueues, event/status pages, or PCI mappings.
- Receive context reference counting is central to user context sharing and interrupt safety; missing get/put pairs can leak contexts or free them while in use.
- `hfi1_init()` allocates event/status pages even during initialization paths where earlier context setup failed; later cleanup must tolerate partial allocation.
- Eager buffer allocation dynamically halves buffer size and repartitions already allocated buffers. Boundary conditions around MTU, group size, and maximum TID counts are important.
- `shutdown_device()` is not a full free path; it must leave enough state for reinitialization while making hardware quiet for remove/error handling.
- Module parameter sanitization affects hardware programming and user ABI-visible context sizing.

## Test and Build Signals

- Build coverage should include module parameter definitions, PCI driver registration, hrtimer/workqueue APIs, DMA allocation, xarray APIs, and RDMA rvt allocation.
- Probe success is signaled by IB registration, debugfs setup, `/dev/hfi1_<unit>` creation, SDMA start, initialized status bits, and link bring-up attempts.
- Remove/unload should complete with no live users, empty `hfi1_dev_table`, no workqueue/timer leaks, and no DMA allocation leaks.
- Fault-injection tests should cover allocation failures in context arrays, eager buffers, status/event pages, workqueues, PCI init, IB registration, char-device creation, and SDMA start.
