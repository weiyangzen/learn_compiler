# Research: sources/linux/drivers/infiniband/core/uverbs_std_types_wq.c

## Purpose

`uverbs_std_types_wq.c` implements work queue creation and destruction for uverbs. It supports receive work queues (`IB_WQT_RQ`) with PD, CQ, optional async event FD, creation flags, negotiated size outputs, and destroy event-count reporting.

## Important APIs and Data Structures

The main handlers are `UVERBS_METHOD_WQ_CREATE` and `UVERBS_METHOD_WQ_DESTROY`; hardware cleanup is in `uverbs_free_wq()`. Important structures include `ib_wq`, `ib_uwq_object`, `ib_wq_init_attr`, `ib_pd`, and `ib_cq`.

Attributes include WQ handle, PD handle, WQ type, user handle, max WR, max SGE, flags, CQ handle, optional event FD, response max WR, response max SGE, optional WQ number, and driver `UHW`.

## Control Flow

Create resolves the PD and CQ objects, reads allowed creation flags, max SGE, max WR, user handle, and WQ type. It rejects any type other than `IB_WQT_RQ`. It binds an optional async event FD, initializes the event list, sets the event handler and context, and calls provider `create_wq()`.

On success it stores the WQ in the uobject, fills WQ metadata, sets use count, increments PD and CQ use counts, finalizes the new object, and returns negotiated max WR, max SGE, and WQ number. On provider failure it releases the event FD reference. Destroy reports async event count, while `uverbs_free_wq()` calls `ib_destroy_wq_user()` and releases event state.

## Dependencies

The file depends on `rdma/uverbs_std_types.h`, `rdma_core.h`, and `uverbs.h`. It relies on provider `create_wq`, RDMA core `ib_destroy_wq_user()`, uverbs flag parsing, and event helpers from `uverbs_main.c`.

## Integration Points

WQs can be used by RWQ indirection tables and other receive-side steering features. They depend on PD and CQ objects and optionally async event FDs. The WQ object tree is registered in `uverbs_uapi.c`, and WQ events are emitted through `ib_uverbs_wq_event_handler()`.

## Risks

The main risks are dependency use-count balancing and optional CQ handling. The declaration marks CQ optional, but the handler unconditionally obtains it, so the effective ABI expects a valid CQ for creation. Flags must remain restricted to the allowed WQ bits. Event FD references must be dropped on create failure and destroy.

## Test and Build Signals

Tests should create valid RQ WQs, reject unsupported WQ types, test invalid flags, verify negotiated response fields, destroy with event counter output, ensure busy dependencies prevent PD/CQ teardown, and remove providers with WQs still allocated.
