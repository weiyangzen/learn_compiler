# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/hash_fn/probe_fn_base.hpp

## Purpose
- Defines the minimal polymorphic-looking base interface for probe functions.

## Important APIs/Data Structures
- Provides `probe_fn_base` with only a protected trivial destructor.

## Control Flow
- No runtime logic is implemented here; it exists to give probe policies a common base type.

## Dependencies
- Only depends on `<functional>` in this snapshot.
- Includes: functional.

## Integration Points
- Useful as a tag/base in custom probe policy hierarchies.

## Risks
- The base does not enforce any actual API, so concept mismatches are caught only when templates instantiate concrete operations.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Macro conditions visible in the file include: PB_DS_PROBE_FN_BASE_HPP.
- Source size is 60 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
