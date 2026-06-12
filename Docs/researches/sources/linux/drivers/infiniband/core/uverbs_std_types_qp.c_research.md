# Research: sources/linux/drivers/infiniband/core/uverbs_std_types_qp.c

## Purpose

`uverbs_std_types_qp.c` implements queue pair creation and destruction through the ioctl uverbs object model. It handles normal RC/UC/UD/raw packet/driver QPs, XRC target and initiator cases, optional SRQ, optional RWQ indirection tables, event FD binding, creation flags, capability negotiation, multicast cleanup, and destroy response counters.

## Important APIs and Data Structures

The key handlers are `UVERBS_METHOD_QP_CREATE` and `UVERBS_METHOD_QP_DESTROY`; hardware cleanup is in `uverbs_free_qp()`. Helper functions are `check_creation_flags()` and `set_caps()`.

Important structures include `ib_qp`, `ib_uqp_object`, `ib_qp_init_attr`, `ib_uverbs_qp_cap`, `ib_pd`, `ib_cq`, `ib_srq`, `ib_xrcd`, and `ib_rwq_ind_table`. Attributes cover handles for PD, XRCD, SRQ, send/receive CQs, indirection table, user handle, caps, QP type, flags, source QPN, event FD, response caps, and response QP number.

## Control Flow

Create reads capabilities, user handle, and QP type, then branches by type. XRC target QPs must not supply PD, CQs, SRQ, or indirection table and must resolve an XRCD. Raw packet QPs require raw capability. Other supported types require PD and either normal CQ bindings or an RWQ indirection table with restricted receive-side attributes.

The handler validates create flags, optionally reads source QPN, validates SRQ compatibility with XRC rules, binds an async event file, initializes event and multicast lists, maps the uverbs `SQ_SIG_ALL` flag into `sq_sig_type`, applies requested caps, and calls `ib_create_qp_user()`. On success it increments QP use counts, records XRCD references for XRC target QPs, stores the QP in the uobject, finalizes creation, returns negotiated caps, and returns QP number.

Destroy reports async events seen on the QP. Actual cleanup in `uverbs_free_qp()` rejects user-triggered destroy while multicast attachments remain, forcibly detaches multicast on cleanup paths, calls `ib_destroy_qp_user()`, decrements XRCD reference counts, and releases event state.

## Dependencies

The file depends on `rdma/uverbs_std_types.h`, `rdma_core.h`, `uverbs.h`, and `core_priv.h`. It uses RDMA core QP creation/destruction, raw capability checks, multicast detach helpers, and event handlers from `uverbs_main.c`.

## Integration Points

QP creation consumes PD, CQ, SRQ, XRCD, RWQ indirection table, and async event FD objects from other standard type files. QP events are delivered through `ib_uverbs_qp_event_handler()`. The QP object tree is registered by `uverbs_uapi.c`.

## Risks

QP type branching is dense and easy to regress. Invalid combinations of XRCD, SRQ, CQs, PD, and indirection table must be rejected. Raw packet capability checks enforce privilege. Multicast attachment lifetime is unusual because multicast entries are not uobjects; explicit user destroy refuses busy multicast lists while cleanup paths detach them. Event FD reference cleanup on create failure is also important.

## Test and Build Signals

Tests should cover each QP type, invalid attribute combinations, raw packet permission failures, SQ signaling flag translation, negotiated capability output, XRC target reference counts, destroy while multicast-attached, event counter reporting, and provider removal with live QPs.
