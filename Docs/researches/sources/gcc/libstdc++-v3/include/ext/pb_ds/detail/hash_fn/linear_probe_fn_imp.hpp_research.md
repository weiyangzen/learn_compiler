# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/hash_fn/linear_probe_fn_imp.hpp

## Purpose
- Implements the canonical linear probing offset function.

## Important APIs/Data Structures
- Defines `swap` and `operator()(size_type i) const` returning `i`.

## Control Flow
- The `i`-th collision simply advances by `i`, producing a contiguous probe sequence after the initial hash.

## Dependencies
- Depends on the parent ranged-probe composition logic rather than any local state.
- Includes: none directly in this file.

## Integration Points
- A standard `Probe_Fn` choice for `ranged_probe_fn` and `gp_ht_map_`.

## Risks
- Linear probing is sensitive to clustering; performance collapses if resize policy allows high occupancy.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Macro conditions visible in the file include: PB_DS_CLASS_C_DEC, PB_DS_CLASS_T_DEC.
- Source size is 56 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
