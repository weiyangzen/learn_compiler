# Research: sources/linux/drivers/infiniband/sw/rdmavt/ah.h

## Purpose
This header declares the rdmavt address-handle verbs implemented in `ah.c`. It is the local interface used by rdmavt device registration code.

## Important APIs/Data Structures
It declares `rvt_create_ah()`, `rvt_destroy_ah()`, `rvt_modify_ah()`, and `rvt_query_ah()`. It includes `rdma/rdma_vt.h` for rdmavt object types and RDMA core declarations.

## Control Flow
There is no runtime flow in the header. The declared functions are called by RDMA core when registered in an rdmavt-backed device's operations.

## Dependencies
It depends on RDMA core and rdmavt public structures from `rdma_vt.h`.

## Integration Points
The header is included by `ah.c` and by rdmavt setup code that binds AH operations into an `ib_device`.

## Risks
The header does not declare `rvt_check_ah()`, even though that function is exported from `ah.c`; external users must include another declaration if they need it.

## Test/Build Signals
Compile-time checks ensure prototypes match RDMA core callback signatures. AH operation tests should cover all declared functions.
