# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/left_child_next_sibling_heap_/policy_access_fn_imps.hpp

## Purpose
- Exposes the embedded comparator policy from the heap backend.

## Important APIs/Data Structures
- Defines const and non-const `get_cmp_fn()` returning `*this`.

## Control Flow
- The accessor is trivial because the heap inherits `Cmp_Fn` directly.

## Dependencies
- Depends on the inheritance layout of `left_child_next_sibling_heap`.
- Includes: none directly in this file.

## Integration Points
- Provides the standard policy-access pattern used across PBDS backends.

## Risks
- Mutable comparator access after nodes are already arranged can break heap invariants if callers change comparison semantics.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/left_child_next_sibling_heap_/left_child_next_sibling_heap_.hpp`.
- Macro conditions visible in the file include: PB_DS_CLASS_C_DEC, PB_DS_CLASS_T_DEC.
- This header is declaration-heavy or sample-oriented; successful use depends on definitions supplied elsewhere or by the user.
- Source size is 55 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
