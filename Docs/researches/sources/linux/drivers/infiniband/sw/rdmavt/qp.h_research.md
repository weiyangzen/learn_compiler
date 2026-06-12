# Research: sources/linux/drivers/infiniband/sw/rdmavt/qp.h

## Purpose
`qp.h` is the local RDMAVT QP interface header. It exposes the QP, receive queue, send queue, shared receive queue posting, and working-set-size initialization functions implemented mainly in `qp.c`.

## Important APIs/Data Structures
The header declares `rvt_driver_qp_init`, `rvt_qp_exit`, QP verbs (`rvt_create_qp`, `rvt_modify_qp`, `rvt_destroy_qp`, `rvt_query_qp`), posting functions (`rvt_post_recv`, `rvt_post_send`, `rvt_post_srq_recv`), WSS lifecycle (`rvt_wss_init`, `rvt_wss_exit`), and `rvt_alloc_rq`. It includes `<rdma/rdmavt_qp.h>`, which provides the public/internal structures such as `struct rvt_qp`, `struct rvt_rq`, and `struct rvt_swqe`.

## Control Flow
This header has no executable control flow. It defines the callable surface that `vt.c` installs into `ib_device_ops` and that SRQ code uses for receive queue allocation and SRQ receive posting.

## Dependencies
The only direct dependency is `rdmavt_qp.h`. The prototypes depend on RDMA core types such as `struct ib_qp`, `struct ib_qp_init_attr`, `struct ib_qp_attr`, `struct ib_recv_wr`, `struct ib_send_wr`, `struct ib_srq`, and `struct ib_udata`.

## Integration Points
`vt.h` includes this header so the main RDMAVT module can register QP callbacks. `srq.c` uses `rvt_alloc_rq`. Lower drivers indirectly depend on these prototypes when using the RDMAVT verbs implementation rather than overriding QP operations.

## Risks
The main risk is interface drift: changing a prototype here requires corresponding changes in `qp.c`, `vt.c`, and any driver code that calls helper functions. Because the header forwards verbs entry points, signature mismatches would break module builds early.

## Test/Build Signals
Successful compilation of `rdmavt` and its users is the primary signal. Exercising QP/SRQ verbs validates that these declarations remain aligned with the implementation installed by `vt.c`.
