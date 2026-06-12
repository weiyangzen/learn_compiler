# Research: sources/gcc/libstdc++-v3/config/locale/gnu/time_members.h

## Purpose
Provides inline constructors and destructor for the GNU `__timepunct` wrapper that backs locale-sensitive time formatting/parsing.

## Important APIs/Data Structures
- `__timepunct<_CharT>` stores `_M_data`, `_M_c_locale_timepunct`, and `_M_name_timepunct`.
- Constructors accept default construction, cache injection, or an explicit `__c_locale` plus locale name.
- The destructor frees the name copy, deletes the cache, and destroys the cloned locale handle.

## Control Flow
- Default and cache-taking constructors point `_M_name_timepunct` at the C-locale sentinel and then call `_M_initialize_timepunct()`.
- The explicit-locale constructor copies the locale name only when it differs from the C-locale sentinel, then initializes inside a try/catch block so the copied name is freed if initialization throws.
- Destruction mirrors that ownership model exactly.

## Dependencies
- Depends on the surrounding libstdc++ locale declarations for `__timepunct`, `__timepunct_cache`, `_S_get_c_name`, and `_S_destroy_c_locale`.

## Integration Points
- Paired directly with `config/locale/gnu/time_members.cc`, which fills the cache and locale handle this header owns.
- Any lifetime change here affects both `time_get` and `time_put` because they share the same internal backend object.

## Risks
- Ownership is split across multiple members, so constructor/destructor symmetry is important.
- The constructor that accepts an existing cache pointer assumes cache ownership semantics that must stay aligned with callers.

## Test/Build Signals
- Build-time signal: header-only definitions must stay ABI-compatible with the out-of-line implementation.
- Useful tests construct and destroy time facets for both C and named locales, including exception paths during initialization.
