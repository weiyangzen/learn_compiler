# Research: sources/linux/drivers/infiniband/core/uverbs_std_types_cq.c

## Purpose

`uverbs_std_types_cq.c` implements completion queue uverbs objects. It handles CQ creation with optional completion channel, async event FD, userspace memory or dma-buf backed buffers, creation response values, destruction, and cleanup of completion and async event accounting.

## Important APIs and Data Structures

The main handlers are `UVERBS_METHOD_CQ_CREATE` and `UVERBS_METHOD_CQ_DESTROY`. `uverbs_free_cq()` destroys the hardware CQ and releases event state. The object declaration allocates `struct ib_ucq_object` as the uobject wrapper.

Important structures include `ib_cq`, `ib_ucq_object`, `ib_cq_init_attr`, `ib_uverbs_completion_event_file`, `ib_umem`, and `ib_umem_dmabuf`. Attributes cover CQE count, user handle, completion vector, flags, completion channel FD, async event FD, optional buffer virtual address, optional buffer FD/offset/length, response CQE, and driver `UHW`.

## Control Flow

Create validates provider support for `create_cq` or `create_user_cq` and `destroy_cq`. It reads completion vector, CQE count, user handle, and allowed flags, resolves optional completion and async event files, verifies the completion vector, and initializes event lists. If a buffer virtual address is supplied, it requires `create_user_cq`, rejects dma-buf attributes, and pins user memory with `ib_umem_get()`. If a buffer FD is supplied, it requires offset and length, rejects VA, and pins a dma-buf with `ib_umem_dmabuf_get_pinned()`.

The handler allocates an `ib_cq`, initializes event callbacks, context, `umem`, use count, and restrack state, then calls the provider. On success it stores the CQ in the uobject, records the user handle, adds the restrack entry, finalizes the create, and returns the final CQE count. On failure it releases pinned memory, restrack state, and event FD references.

Destroy runs after the framework has taken the object for destruction. It reports completion and async event counters to userspace. Actual hardware destruction is in `uverbs_free_cq()`.

## Dependencies

The file depends on `rdma/uverbs_std_types.h`, `rdma_core.h`, `uverbs.h`, and `restrack.h`. It integrates with UMEM, dma-buf UMEM, RDMA restrack, event queues, and provider CQ operations.

## Integration Points

CQ objects are referenced by QP and WQ creation and completion event channels. Completion events are delivered through `ib_uverbs_comp_handler()` in `uverbs_main.c`. The CQ object tree is chained into the uAPI by `uverbs_uapi.c`.

## Risks

Risks include incorrect validation of mutually exclusive buffer forms, leaking event FD references on create failure, provider misuse of an already supplied `umem`, completion vector bounds, and preserving event counters through destroy. The warning that a driver must not replace a provided `umem` is an important provider contract check.

## Test and Build Signals

Test signals include creating CQs with legacy provider allocation, user VA buffers, dma-buf buffers, completion channels, async event FDs, invalid vector values, missing paired buffer attributes, destroy response counters, and provider removal with pending events. Build coverage should include UMEM and dma-buf configurations.
