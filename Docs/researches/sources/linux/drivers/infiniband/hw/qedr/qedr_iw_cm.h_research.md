# Research: sources/linux/drivers/infiniband/hw/qedr/qedr_iw_cm.h

## Purpose
`qedr_iw_cm.h` declares the qedr iWARP connection-manager entry points used when the driver registers iWARP-specific `ib_device_ops`.

## Important APIs/Data Structures
- Includes `<rdma/iw_cm.h>` for `iw_cm_id` and `iw_cm_conn_param`.
- Declares connection lifecycle callbacks: `qedr_iw_connect`, `qedr_iw_create_listen`, `qedr_iw_destroy_listen`, `qedr_iw_accept`, and `qedr_iw_reject`.
- Declares QP reference/lookup hooks: `qedr_iw_qp_add_ref`, `qedr_iw_qp_rem_ref`, and `qedr_iw_get_qp`.

## Control Flow
This header has no runtime control flow. It provides prototypes that let `main.c` install iWARP callbacks and lets `qedr_iw_cm.c` define them consistently.

## Dependencies
- Depends on RDMA iWARP CM and ib_core declarations for `struct iw_cm_id`, `struct iw_cm_conn_param`, `struct ib_qp`, and `struct ib_device`.
- Implementations depend on `qedr.h` private state, but this header intentionally exposes only RDMA core-facing types.

## Integration Points
- `main.c` includes this header and assigns these functions in `qedr_iw_dev_ops`.
- QP lifetime hooks integrate ib_core iWARP CM references with `struct qedr_qp` krefs in the implementation.
- `qedr_iw_get_qp` allows RDMA CM to resolve QP numbers through the provider.

## Risks
- Prototype changes must stay aligned with `struct ib_device_ops`; RDMA core callback signature changes will require header and implementation updates together.
- No include guard is present in the file, so repeated inclusion relies on normal build discipline and can become fragile if definitions are added later.
- The header does not forward-declare `struct ib_qp` or `struct ib_device`; it relies on included RDMA headers providing them.

## Test/Build Signals
- Build qedr with iWARP support enabled and verify `main.c` compiles when assigning every declared function to `ib_device_ops`.
- Link success confirms each declared function is implemented by `qedr_iw_cm.c`.
- CM smoke tests exercise all declared callbacks through RDMA CM active and passive iWARP paths.
