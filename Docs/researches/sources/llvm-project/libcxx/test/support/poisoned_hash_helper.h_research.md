# Research: sources/llvm-project/libcxx/test/support/poisoned_hash_helper.h

## Purpose
Tests enabled and disabled `std::hash` specializations, especially when keys are passed through implicit conversions and cvref variations.

## Important APIs/Data Structures
Defines `can_hash`, `ConvertibleToSimple`, `ConvertibleTo`, `test_hash_enabled`, `test_hash_disabled`, marker types `Enum`, `EnumClass`, `Class`, `LibraryHashTypes`, and `test_library_hash_specializations_available`.

## Control Flow
SFINAE probes whether invoking a hash object returns `std::size_t`. Enabled-hash tests assert constructibility, assignment, swappability, hashability for cvref and convertible keys, and deterministic equality for repeated calls. Disabled-hash tests assert the inverse.

## Dependencies
Uses `<functional>`, `<cassert>`, `<cstddef>`, `<type_traits>`, `<utility>`, `test_macros.h`, and `type_algorithms.h`.

## Integration Points
Hash header tests include this helper to verify the standard enabled/disabled hash contract for arithmetic, enum, pointer, and library-provided types.

## Risks
The helper assumes disabled hashes are not constructible or invocable. Vendor extensions can require explicit test adjustments.

## Test/Build Signals
Static assertions catch conformance failures; `assert(h(key) == h(key))` checks runtime consistency.
