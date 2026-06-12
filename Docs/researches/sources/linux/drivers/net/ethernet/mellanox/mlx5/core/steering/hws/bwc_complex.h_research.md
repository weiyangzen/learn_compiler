# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/bwc_complex.h

## Purpose
`bwc_complex.h` declares the complex BWC matcher/rule interface used when a match mask cannot fit into a single HWS definer. It represents a large match as a chain of simple submatchers connected by metadata register C6.

## Important APIs and Data Structures
- `MLX5HWS_BWC_COMPLEX_MAX_SUBMATCHERS` limits a complex match to four submatchers.
- `struct mlx5hws_bwc_complex_subrule_data` stores a match tag, refcount, chain ID, RTCs copied during resize, move marker, and hash node for deduplicated subrules.
- `struct mlx5hws_bwc_complex_submatcher` owns an optional isolated table, a jump-to-table action, a simple BWC matcher, a hash table of subrules, an ID allocator for chain IDs, and a mutex protecting both.
- `struct mlx5hws_bwc_matcher_complex_data` stores the submatcher array, count, and shared metadata/last actions.
- Public APIs detect complex masks, create/destroy complex matchers, move complex matchers during resize, and create/destroy complex rules.

## Control Flow
The first submatcher lives in the original table and is also the user-visible BWC matcher. Later submatchers live in isolated tables and are reached by actions from previous subrules. Non-final subrules set register C6 and jump to the next isolated table; the final subrule executes the user's original actions.

## Dependencies
The header depends on BWC matcher/rule types, HWS tables, actions, rules, rhashtable, IDA, refcounting, and mutexes.

## Integration Points
`bwc.c` calls the complex create/destroy/move/rule operations when `mlx5hws_bwc_match_params_is_complex()` reports that a mask exceeds a single definer. Action update walks `next_subrule` and updates the final subrule.

## Risks
- Chain ID uniqueness and refcounted deduplication are correctness-critical; stale or duplicated IDs can connect unrelated subrules.
- Isolated table ownership differs for first vs later submatchers.
- The four-submatcher limit can reject very broad masks with `-E2BIG`.
- Resize must preserve RTCs for duplicate subrules that share one physical rule.

## Test/Build Signals
Signals include complex detection for too-large masks, split matcher creation, isolated table creation and default miss connection, duplicate subrule refcounting, complex rule create/destroy chains, action update hitting the final subrule, and resize of first and non-first submatchers.
