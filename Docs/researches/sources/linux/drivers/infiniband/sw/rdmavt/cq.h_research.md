# Research: sources/linux/drivers/infiniband/sw/rdmavt/cq.h

## Purpose
This header declares rdmavt completion queue operations and driver-level CQ workqueue initialization/cleanup hooks.

## Important APIs/Data Structures
It declares `rvt_create_cq()`, `rvt_destroy_cq()`, `rvt_req_notify_cq()`, `rvt_resize_cq()`, `rvt_poll_cq()`, `rvt_driver_cq_init()`, and `rvt_cq_exit()`. It includes `rdma/rdma_vt.h` and `rdma/rdmavt_cq.h`.

## Control Flow
There is no runtime flow in the header. The functions are invoked through RDMA core callbacks and rdmavt driver init/exit paths.

## Dependencies
It depends on RDMA core CQ types, uverbs attribute bundle declarations, and rdmavt CQ structures.

## Integration Points
rdmavt setup code uses these prototypes to register CQ support. Other rdmavt source files can include this header when they need CQ lifecycle operations.

## Risks
`rvt_cq_enter()` is exported by `cq.c` but not declared here, so users may rely on another public header for that producer-side API.

## Test/Build Signals
Compile-time signals are matching callback signatures. Runtime coverage should exercise all declared callbacks and driver init/exit ordering.
