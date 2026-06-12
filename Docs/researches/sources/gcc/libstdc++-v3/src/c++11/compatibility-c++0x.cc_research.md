# Research: sources/gcc/libstdc++-v3/src/c++11/compatibility-c++0x.cc

## Purpose
Collects several C++0x-era ABI compatibility definitions: legacy `lock_error`, old `hash` instantiations, `chrono::system_clock::is_monotonic`, and the pre-_V2 `error_category` family.

## Important APIs/data structures
- Preprocessor remapping forces inclusion of old ABI entities from `<string>` and `<system_error>` with `_GLIBCXX_USE_CXX11_ABI 0`.
- Defines compatibility `hash<string>`, `hash<const string&>`, optional wide-string hashes, and `hash<error_code>`.
- Defines a legacy `std::error_category` class and singleton `generic_category` / `system_category` instances.
- Exposes old chrono compatibility through `chrono::system_clock::is_monotonic`.

## Control flow
- Enforces compilation as C++11 and rejects gnu-versioned-namespace builds where this compatibility layer is unnecessary.
- Provides simple out-of-line hash implementations that delegate to `_Hash_impl`.
- Builds compatibility error-category singletons in an anonymous namespace and routes default/equivalence behavior through modern `_V2` categories where needed.
- Uses stringified `strerror` messages for both generic and system categories.

## Dependencies
- `<string>`, `<system_error>`, and `<cstring>`.
- Shared-library and ABI configuration macros determine whether the file contributes code.

## Integration points
- Compiled from `src/Makefile.am` as one of the C++0x compatibility objects linked directly into `libstdc++`.
- Preserves old exported symbols and object layouts for pre-inline-namespace consumers.

## Risks
- This code intentionally straddles old and new ABI views, so name-remapping mistakes are dangerous.
- Error-category equivalence semantics are subtle and depend on matching modern `_V2` categories correctly.
- Locale-sensitive message formatting is intentionally simplistic and noted as incomplete in comments.

## Test/build signals
- Explicit `-std=gnu++11` object rules in `src/Makefile.am`.
- Best validation is ABI regression testing against binaries built with older libstdc++ releases plus targeted `system_error` and `hash` symbol checks.
