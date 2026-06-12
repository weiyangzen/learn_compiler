# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/diag/en_rep_tracepoint.h

## Purpose
Declares the Ethernet representor neighbor-update tracepoint for observing offloaded neighbor state changes.

## Important APIs/Data Structures
- `TRACE_EVENT(mlx5e_rep_neigh_update)` records neighbor pointer, device name, vport, MAC, IPv4 address, and connected flag.
- Includes `en_rep.h` for representor neighbor structures.

## Control Flow
Tracepoint users call `trace_mlx5e_rep_neigh_update(...)`; the tracepoint copies fields into its ring-buffer entry and formats them for tracing output.

## Dependencies
Depends on kernel tracepoint infrastructure, trace sequences, and mlx5 representor data definitions.

## Integration Points
Representor and eswitch neighbor-management code can use this tracepoint for diagnostics around neighbor updates.

## Risks
Trace payload assumes source objects remain valid while `TP_fast_assign` copies fields. Format or field changes can break userspace trace parsers.

## Test/Build Signals
Build with tracing should generate the event. Runtime validation is event visibility under the `mlx5` trace system during representor neighbor changes.
