# Research: sources/linux/drivers/infiniband/core/uverbs_std_types_srq.c

## Purpose

`uverbs_std_types_srq.c` implements shared receive queue creation and destruction. It supports basic SRQs, XRC SRQs, and tag-matching SRQs, including optional CQ and async event FD integration and destroy event-count reporting.

## Important APIs and Data Structures

The main handlers are `UVERBS_METHOD_SRQ_CREATE` and `UVERBS_METHOD_SRQ_DESTROY`; cleanup is in `uverbs_free_srq()`. Important structures include `ib_srq`, `ib_usrq_object`, `ib_srq_init_attr`, `ib_pd`, `ib_cq`, and `ib_xrcd`.

Attributes include SRQ handle, PD handle, SRQ type, user handle, max WR, max SGE, SRQ limit, optional XRCD handle, optional CQ handle, optional max tag count, optional async event FD, response max WR/SGE, optional response SRQ number, and driver `UHW`.

## Control Flow

Create reads common limits and type, resolves an optional CQ when the selected SRQ type requires one, and branches by SRQ type. XRC SRQs require a valid XRCD object and increment the corresponding user XRCD reference count. Tag-matching SRQs read max tag count. Basic SRQs need no extra type-specific data.

The handler binds an optional async event FD, initializes the event list, sets the event handler and user handle, and calls `ib_create_srq_user()`. On success it stores the SRQ in the uobject, finalizes creation, returns negotiated max WR and max SGE, and returns an XRC SRQ number for XRC SRQs. On failure it drops the event FD reference and decrements the XRCD reference if one was taken.

Destroy reports the number of async events observed. Actual hardware cleanup calls `ib_destroy_srq_user()`, decrements the XRCD reference for XRC SRQs, and releases event state.

## Dependencies

The file depends on `rdma/uverbs_std_types.h`, `rdma_core.h`, and `uverbs.h`. It relies on RDMA core helpers `ib_srq_has_cq()`, `ib_create_srq_user()`, and `ib_destroy_srq_user()`, plus event helpers from `uverbs_main.c`.

## Integration Points

SRQs are referenced by QP creation in `uverbs_std_types_qp.c`. XRC SRQs share XRCD lifetime state with XRCD and XRC QP handling. The SRQ object tree is chained into the core uAPI by `uverbs_uapi.c`, and SRQ events are delivered through async event FDs.

## Risks

The most important risks are type-specific attribute validation and reference balancing. XRC SRQs must not outlive their XRCD references, and failure paths must undo refcount increments. CQ requirements must follow `ib_srq_has_cq()`. Event FD references must be released on failed create and final destroy.

## Test and Build Signals

Tests should create and destroy basic, XRC, and tag-matching SRQs, cover missing or invalid XRCD/CQ attributes, validate negotiated output fields, trigger SRQ events, verify destroy event counters, and remove the provider with live SRQs.
