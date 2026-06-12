# Research: sources/linux/drivers/infiniband/sw/rdmavt/srq.h

## Purpose
`srq.h` declares the RDMAVT shared receive queue verbs interface implemented in `srq.c`.

## Important APIs/Data Structures
It exposes `rvt_driver_srq_init`, `rvt_create_srq`, `rvt_modify_srq`, `rvt_query_srq`, and `rvt_destroy_srq`. The declarations use RDMA core `struct ib_srq`, `struct ib_srq_init_attr`, `struct ib_srq_attr`, `enum ib_srq_attr_mask`, `struct ib_udata`, and RDMAVT `struct rvt_dev_info` from `<rdma/rdma_vt.h>`.

## Control Flow
The header has no runtime control flow. It defines the function contract used by `vt.c` to register SRQ verbs and by RDMAVT code that initializes per-device SRQ accounting.

## Dependencies
The direct dependency is `<rdma/rdma_vt.h>`, which supplies device and SRQ-related RDMAVT types and RDMA core includes.

## Integration Points
`vt.h` includes this header, and `vt.c` installs the declared functions in `rvt_dev_ops`. Lower drivers that use RDMAVT SRQ handling depend on this interface indirectly through the module registration path.

## Risks
Interface changes are build-breaking across `srq.c`, `vt.c`, and any direct callers. Because SRQ verbs cross the kernel/user ABI through `ib_udata`, prototype and type stability matters.

## Test/Build Signals
Successful RDMAVT build and verbs registration are the main signals. SRQ verbs runtime tests confirm that the registered function table matches the declarations.
