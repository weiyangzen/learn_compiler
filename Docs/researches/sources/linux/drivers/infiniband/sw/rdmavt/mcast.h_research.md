# Research: sources/linux/drivers/infiniband/sw/rdmavt/mcast.h

## Purpose
This header declares rdmavt multicast initialization, attach, detach, and tree-empty query helpers.

## Important APIs/Data Structures
It declares `rvt_driver_mcast_init()`, `rvt_attach_mcast()`, `rvt_detach_mcast()`, and `rvt_mcast_tree_empty()`. It includes `rdma/rdma_vt.h` for QP, GID, and device types.

## Control Flow
There is no runtime flow in the header. The declared operations are used by rdmavt driver setup and RDMA core multicast verbs.

## Dependencies
It depends on RDMA VT public structures and RDMA core `struct ib_qp`/`union ib_gid` declarations.

## Integration Points
rdmavt setup code initializes multicast state with this API. QP multicast verbs use the attach/detach functions.

## Risks
`rvt_mcast_find()` is exported by the implementation but not declared in this header, so multicast packet delivery code may rely on another declaration path.

## Test/Build Signals
Compile-time signals validate attach/detach callback signatures. Runtime tests should call the declared functions through RDMA multicast operations.
