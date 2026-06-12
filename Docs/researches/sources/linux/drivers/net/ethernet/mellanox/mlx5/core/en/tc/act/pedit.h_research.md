# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/pedit.h

## Purpose
Declares shared pedit parse data structures used by TC action parsing.

## Important APIs and Data Structures
Defines `struct pedit_headers`, holding original and modified header snapshots for Ethernet, IP, TCP, and UDP variants. Defines `struct pedit_headers_action`, which combines header snapshots with per-field action metadata.

## Control Flow
This header has no runtime control flow. It provides mutable parse storage that pedit and VLAN-mangle parsers fill before later modify-header construction consumes it.

## Dependencies
Includes `en_tc.h` for mlx5e TC structures and header definitions.

## Integration Points
Included by `act.h`, `pedit.c`, and VLAN mangle code. The structures live in action parse attributes and bridge action parsing to hardware modify-header generation.

## Risks
The structures mirror packet headers; layout drift or missing fields can make pedit offsets resolve incorrectly. Because multiple actions can update the same parse storage, ordering and conflict handling matter.

## Test/Build Signals
Compile-time structure users validate field availability. Runtime signals are correct pedit and VLAN rewrite offloads with expected modified headers.
