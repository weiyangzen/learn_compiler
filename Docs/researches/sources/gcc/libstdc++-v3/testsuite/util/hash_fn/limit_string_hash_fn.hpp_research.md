# Research: sources/gcc/libstdc++-v3/testsuite/util/hash_fn/limit_string_hash_fn.hpp

## Purpose
This header defines a simple string hash functor that hashes only a bounded prefix of the string, with the bound stored in a mutable static data member.

## Important APIs/Data Structures
- `struct limit_string_hash_fn`.
- Static data member `size_t _S_max`.
- `operator()(const std::string&)` computes a rolling base-5 hash over up to `_S_max` characters.

## Control Flow
- Iterates from `begin()` to `end()` while a loop counter remains below `_S_max`.
- Updates `ret = ret * 5 + current_char`.
- Returns the computed prefix hash.

## Dependencies
- Includes `<string>`.

## Integration Points
- Intended for PBDS tests that want a controllable hash-prefix limit without changing call sites.

## Risks
- `_S_max` is global mutable state shared across translation units that include the definition, which can be fragile.
- The loop counter `i` is declared but never incremented, so the current implementation effectively ignores `_S_max` and hashes the full string; that is the most notable behavioral risk in this file.

## Test/Build Signals
- No direct tests in this file.
- Any test expecting prefix-limited hashing may expose the missing counter increment.
