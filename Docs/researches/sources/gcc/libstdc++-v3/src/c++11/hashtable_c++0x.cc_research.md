# Research: sources/gcc/libstdc++-v3/src/c++11/hashtable_c++0x.cc

## Purpose
This file supplies C++11-era hashtable policy definitions, specifically the prime-based rehash policy used by unordered containers. It also pulls in shared auxiliary hashtable code through an included `.cc` fragment.

## Important APIs/Data Structures
The main definitions are `__detail::_Prime_rehash_policy::_M_next_bkt` and `_M_need_rehash`. Important data include the local `__fast_bkt` table, the shared `__prime_list`, `_M_max_load_factor`, `_M_next_resize`, and `_S_growth_factor`.

## Control Flow
`_M_next_bkt` first handles small bucket-count requests through `__fast_bkt`, then binary-searches the prime table for larger values and updates `_M_next_resize`. `_M_need_rehash` compares projected element counts against `_M_next_resize`; if insertion would exceed the threshold it computes a minimum bucket requirement and either requests rehash or refreshes the cached threshold.

## Dependencies
The file requires C++11, includes allocator/hash policy headers, and directly includes `../shared/hashtable-aux.cc` for shared support tables such as `__prime_list`. It depends on floating-point `floor` builtins for threshold calculations.

## Integration Points
Unordered containers use this policy to choose initial bucket counts and decide when growth is needed. The cached resize threshold is a performance optimization that avoids repeated floating-point work during insertion.

## Risks
The comments note that once the largest prime bucket count is reached, `max_load_factor` may no longer be respected. Growth heuristics also mix integer counts with floating-point load-factor math, so edge cases near thresholds deserve regression coverage.

## Test/Build Signals
Good validation includes insertion-heavy tests checking bucket growth behavior, no premature rehashing for small tables, and monotonic bucket-count selection from the prime list. Linkage also depends on the included shared auxiliary implementation staying in sync.
