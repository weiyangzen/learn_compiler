# Research: sources/linux/drivers/infiniband/sw/rdmavt/mr.h

## Purpose
This header declares rdmavt memory-region structures and core MR lifecycle callbacks.

## Important APIs/Data Structures
`struct rvt_mr` wraps `struct ib_mr`, optional `struct ib_umem`, and `struct rvt_mregion mr` as the final member. `to_imr()` converts an `ib_mr` to `rvt_mr`. Declared APIs include driver init/exit, DMA MR creation, user MR registration, deregistration, fast MR allocation, and SG mapping.

## Control Flow
There is no runtime flow in the header. The declared functions are invoked by RDMA core callbacks, rdmavt driver initialization, and MR consumers.

## Dependencies
It includes `rdma/rdma_vt.h`, which defines `rvt_mregion`, PD/device structures, and RDMA core types.

## Integration Points
rdmavt registration code uses these prototypes to expose MR verbs. QP and RC code use `struct rvt_mregion` state populated by the implementation.

## Risks
The comment that `struct rvt_mregion mr` must be last matters for allocation/layout assumptions. External code must not assume `struct rvt_mr` is valid for every `ib_mr` unless it came from rdmavt.

## Test/Build Signals
Compile-time signals validate callback signatures and `container_of()` usage. Runtime tests should cover each declared MR lifecycle operation.
