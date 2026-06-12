# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/list_update_policy/lu_counter_metadata.hpp

## Purpose
- Defines metadata and a helper base for counter-based list-update policies.

## Important APIs/Data Structures
- `lu_counter_metadata<size_type>` stores mutable `m_count` and is constructible only by the friend `lu_counter_policy_base`.
- `lu_counter_policy_base` provides one `operator()` to create initial metadata and another to update metadata and decide whether to move an entry to the front.

## Control Flow
- Initialization seeds a pseudo-random starting count.
- Update increments the count and returns true only when the configured threshold is reached, then resets the counter.

## Dependencies
- Depends on `std::rand()` and on the surrounding update policy passing an appropriate maximum count.
- Includes: none directly in this file.

## Integration Points
- Reusable building block for move-to-front heuristics based on access frequency counters in list-update containers.

## Risks
- Randomized initial counts make behavior less deterministic across runs, which can complicate tests and performance comparisons.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Source size is 87 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
