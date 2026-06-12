# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/goto.c

## Purpose
Implements TC `goto chain` action support for mlx5e offload.

## Important APIs and Data Structures
Defines `mlx5e_tc_act_goto` with validation, parsing, and post-parse hooks. It uses mlx5 chains, eswitch/NIC capabilities, `dest_chain`, parse attributes, and tunnel decap state.

## Control Flow
Validation rejects unsupported flow-table flows, backward chains when unavailable, chains outside hardware range, and packet reformat/decap forwarding when firmware lacks support. Parsing sets forward-destination action and target chain. Post-parse validates decap interactions and prepares restore metadata or rejects unsupported decap-to-chain combinations.

## Dependencies
Includes `act.h`, `en/tc_priv.h`, and `eswitch.h`. Depends on mlx5 chain APIs, eswitch/NIC capabilities, TC flow type helpers, and tunnel restore state.

## Integration Points
Used by TC parser for multi-chain offload in FDB and NIC namespaces. It coordinates with post-action and restore paths when a flow must continue in another chain.

## Risks
Wrong chain validation can create loops or unsupported hardware jumps. Decap plus goto is especially sensitive because restore metadata must preserve tunnel context. Capability differences between FDB and NIC paths must remain aligned with hardware.

## Test/Build Signals
Build verifies chain helper symbols. Runtime signals include accepted forward chain jumps, extack rejection for lower/out-of-range chains, and correct behavior with reformat or decap actions.
