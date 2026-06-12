# Research: sources/linux/drivers/infiniband/sw/rdmavt/mad.h

## Purpose
This header declares rdmavt MAD processing and MAD-agent lifecycle helpers.

## Important APIs/Data Structures
It declares `rvt_process_mad()`, `rvt_create_mad_agents()`, and `rvt_free_mad_agents()`. The process callback signature matches RDMA core MAD handling with input/output MAD headers, sizes, work completion, GRH, and P_Key index output.

## Control Flow
There is no runtime flow in the header. Implementations are called by RDMA MAD core and by rdmavt device initialization/teardown.

## Dependencies
It includes `rdma/rdma_vt.h`, which supplies rdmavt device and port structures plus RDMA core types.

## Integration Points
This header is included by `mad.c` and any rdmavt registration code that wires MAD operations into an RDMA device.

## Risks
The default implementation fails processing, so header users must understand whether a low-level driver substitutes or supplements this behavior.

## Test/Build Signals
Compile-time checks validate the MAD callback signature. Runtime signals include per-port agent creation and expected processing behavior in the final registered device.
