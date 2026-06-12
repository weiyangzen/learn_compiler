# Research: sources/gcc/libstdc++-v3/include/bits/localefwd.h

## Purpose
`bits/localefwd.h` is the lightweight declaration layer for `<locale>`. It exposes the names and template signatures for `std::locale`, locale facets, and the convenience classification/conversion helpers without pulling in the heavy facet implementations.

## Important APIs/Data Structures
- Forward declarations for `locale`, `has_facet`, and `use_facet`.
- Prototypes for convenience helpers such as `isspace`, `isalpha`, `toupper`, and `tolower`.
- Forward declarations for the major locale facet families: `ctype`, `codecvt`, `num_get`, `num_put`, `numpunct`, `collate`, `time_get`, `time_put`, `money_get`, `money_put`, `moneypunct`, and `messages`.
- ABI/versioned namespace wrappers and feature gates for `wchar_t`, `char8_t`, and post-C++11 facet variants.

## Control Flow
This header has no runtime logic. Its control flow is purely compile-time:
- include guards and `_GLIBCXX_*` namespace/version macros select the active declarations;
- feature macros decide whether wide-character and newer character-type specializations are declared;
- implementation headers such as `locale_facets.h` and `locale_facets_nonio.h` later supply definitions that match these declarations.

## Dependencies
- `bits/c++config.h` for ABI/version macros.
- `bits/c++locale.h` for `__c_locale`.
- `iosfwd` for stream buffer iterator declarations.
- `cctype` for classification-related types and compatibility.

## Integration Points
- Included by `<locale>` and other library headers that need locale names without full definitions.
- Establishes the declaration contract that `locale_facets.h`, `locale_facets_nonio.h`, and `bits/codecvt.h` must satisfy.
- The iterator defaults in `num_get`, `num_put`, `time_get`, `time_put`, `money_get`, and `money_put` tie this header directly to stream buffer iterator infrastructure.

## Risks
- Any mismatch between these declarations and later facet definitions becomes an ABI or ODR problem immediately.
- Feature-gated specializations (`wchar_t`, `char8_t`, C++11/C++20 namespace variants) make this header sensitive to configuration drift across translation units.
- Because this is declaration-only, consumers can incorrectly assume availability of functionality that is actually gated in the implementation headers.

## Test/Build Signals
- This header should compile in isolation only as an internal libstdc++ header set; it is not meant to be standalone user input.
- Build behavior is driven by `_GLIBCXX_USE_WCHAR_T`, `_GLIBCXX_USE_CHAR8_T`, and language-version macros.
- Regression signals are mostly compile/link level: declaration mismatches, missing specializations, or iterator default-type breakage in `<locale>` users.
