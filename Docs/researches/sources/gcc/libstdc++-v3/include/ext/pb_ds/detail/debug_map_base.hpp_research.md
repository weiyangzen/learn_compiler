# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/debug_map_base.hpp

## Purpose
- Implements a debug-only key repository used to validate map/set invariants independently of the main container storage.
- Provides common verification hooks reused by multiple PBDS associative containers under `_GLIBCXX_DEBUG`.

## Important APIs/Data Structures
- `debug_map_base<Key, Eq_Fn, Const_Key_Reference>` stores keys in a `std::list<Key>` named `m_keys`.
- Core operations are `insert_new`, `erase_existing`, `clear`, `check_key_exists`, `check_key_does_not_exist`, `check_size`, `swap`, `split`, and `join`.
- A local stream inserter for `std::pair` improves failure diagnostics when map keys are pairs.

## Control Flow
- Mutating operations validate the repository before and after changes with `PB_DS_ASSERT_VALID`.
- Lookup helpers linearly search `m_keys` with the stored equality functor and abort on invariant violations.

## Dependencies
- Depends on `<list>`, `<utility>`, `<cstdlib>`, `<iostream>`, `ext/throw_allocator.h`, and libstdc++ debug macros.
- Only exists when `_GLIBCXX_DEBUG` is enabled.
- Includes: list, utility, cstdlib, iostream, ext/throw_allocator.h, debug/debug.h.

## Integration Points
- Inherited by `gp_hash_table_map_`, `lu_map_`, and other associative backends to cross-check logical contents against physical storage.

## Risks
- Validation cost is linear in the number of keys and can be substantial in debug builds.
- The code aborts on mismatches rather than throwing, which is correct for diagnostics but disruptive if enabled in unexpected environments.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Debug-only assertions or bookkeeping are enabled under `_GLIBCXX_DEBUG`.
- Macro conditions visible in the file include: PB_DS_DEBUG_MAP_BASE_HPP, _GLIBCXX_DEBUG, PB_DS_CLASS_T_DEC, PB_DS_CLASS_C_DEC, _GLIBCXX_STD_C, PB_DS_ASSERT_VALID.
- Source size is 349 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
