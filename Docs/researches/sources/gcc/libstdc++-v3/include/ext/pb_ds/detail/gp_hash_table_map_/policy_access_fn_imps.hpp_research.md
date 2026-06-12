# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/gp_hash_table_map_/policy_access_fn_imps.hpp

## Purpose
- Exposes references to the embedded policy base classes inside the probing hash table.

## Important APIs/Data Structures
- Defines `get_hash_fn`, `get_eq_fn`, `get_probe_fn`, `get_comb_probe_fn`, and `get_resize_policy`, each in const and non-const form.

## Control Flow
- Every accessor simply returns `*this` cast through the relevant base class because the container inherits its policies directly.

## Dependencies
- Depends on the multiple-inheritance layout established in `gp_ht_map_.hpp`.
- Includes: none directly in this file.

## Integration Points
- Provides the user-visible hook for inspecting or mutating policy objects after container construction.

## Risks
- Returning internal policy subobjects by reference exposes mutable state; external changes can invalidate assumptions made by existing entries.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/gp_hash_table_map_/gp_ht_map_.hpp`.
- Macro conditions visible in the file include: PB_DS_CLASS_C_DEC, PB_DS_CLASS_T_DEC.
- This header is declaration-heavy or sample-oriented; successful use depends on definitions supplied elsewhere or by the user.
- Source size is 103 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
