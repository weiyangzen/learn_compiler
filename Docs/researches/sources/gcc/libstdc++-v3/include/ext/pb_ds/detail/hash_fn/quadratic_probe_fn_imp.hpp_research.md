# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/hash_fn/quadratic_probe_fn_imp.hpp

## Purpose
- Implements the canonical quadratic probing offset function.

## Important APIs/Data Structures
- Defines `swap` and `operator()(size_type i) const` returning `i * i`.

## Control Flow
- Each collision uses the square of the probe number as its offset before the combiner maps it into range.

## Dependencies
- Depends on the surrounding ranged-probe composition layer for final bucket computation.
- Includes: none directly in this file.

## Integration Points
- Alternative `Probe_Fn` for probing hash tables when clustering characteristics differ from linear probing.

## Risks
- Quadratic probing requires compatible table sizing to avoid visiting only a subset of buckets.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Macro conditions visible in the file include: PB_DS_CLASS_C_DEC, PB_DS_CLASS_T_DEC.
- Source size is 56 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
