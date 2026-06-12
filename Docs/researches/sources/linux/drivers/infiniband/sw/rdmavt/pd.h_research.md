# Research: sources/linux/drivers/infiniband/sw/rdmavt/pd.h

## Purpose
This header declares the rdmavt protection-domain allocation and deallocation callbacks.

## Important APIs/Data Structures
It declares `rvt_alloc_pd()` and `rvt_dealloc_pd()`, both using RDMA core `struct ib_pd` and optional `struct ib_udata`.

## Control Flow
There is no runtime flow in the header. RDMA core invokes the declared functions through device operations when clients allocate or free PDs.

## Dependencies
It includes `rdma/rdma_vt.h` for rdmavt and RDMA core declarations.

## Integration Points
rdmavt device setup uses this header to register PD operations. MR and QP paths depend on PDs allocated by these callbacks.

## Risks
The header exposes only lifecycle callbacks; consumers needing PD internals must use the rdmavt public structures from `rdma_vt.h`.

## Test/Build Signals
Compile-time signals validate callback signatures. Runtime coverage should allocate/deallocate PDs and verify device counters through behavior at capacity.
