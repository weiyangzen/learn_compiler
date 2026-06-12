# Research: sources/gcc/libgomp/config/gcn/libgomp-gcn.h

## Purpose
This header captures AMD GCN-specific ABI constants and shared structures used by both the device runtime and the host-side plugin/offload machinery.

## Important APIs/Data Structures
Important definitions include LDS offsets such as `GOMP_TEAM_NUM` and `GCN_LOWLAT_HEAP`, default sizing constants, `struct heap`, `struct kernargs_abi`, and `struct output` with its 1024-entry message queue.

## Control Flow
There is no executable flow, but the layout dictates how kernel entry code interprets incoming kernargs and where device code publishes reverse-offload or console-output data.

## Dependencies
It depends on 64-bit pointer and `size_t` assumptions, enforced by the compile-time `#error` at the end, and on host/plugin code using the same struct layouts.

## Integration Points
`team.c`, `target.c`, and host plugin logic all depend on these definitions to agree on LDS layout, temporary arena locations, output queues, and kernel argument ABI.

## Risks
This file is ABI-critical: any layout drift breaks host/device interoperability. The comments also show some naming inheritance from NVPTX, so maintenance requires care not to transpose target assumptions.

## Test/Build Signals
Signals include successful compilation on the expected data model and correct reverse-offload/output behavior when host and device share the same struct layout.
