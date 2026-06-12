# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/sample.h

## Purpose
Declares helper logic for TC sample action parsing.

## Important APIs and Data Structures
Provides declarations used by sample action code, including sample multi-table capability checks tied to flow attributes and device capabilities.

## Control Flow
The header itself has no substantial control flow. It exposes predicates used by the action parser to decide whether sample offload requires a separate post-action table.

## Dependencies
Includes Linux flow offload definitions and `en/tc_priv.h`.

## Integration Points
Included by `tc/act/sample.c` and full sample offload code in `en/tc/sample.c`. It bridges parse-time sample action decisions with offload-time sampler construction.

## Risks
Predicate declarations must stay consistent with the implementation and hardware capability checks. Wrong multi-table classification can break sample plus decap or register-preserving flows.

## Test/Build Signals
Compile-time users validate declarations. Runtime signals are sample offload success across simple and multi-table sample cases.
