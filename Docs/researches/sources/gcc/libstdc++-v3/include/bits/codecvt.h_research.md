# Research: sources/gcc/libstdc++-v3/include/bits/codecvt.h

## Purpose
`bits/codecvt.h` defines libstdc++'s locale conversion facet interfaces and declarations for `std::codecvt` and `std::codecvt_byname`. It provides the abstract protocol for converting between internal and external character encodings and declares the standard specializations used by locale-aware text conversion code.

## Important APIs/Data Structures
- `codecvt_base` contributes the shared `result` enum: `ok`, `partial`, `error`, `noconv`.
- `__codecvt_abstract_base<_InternT, _ExternT, _StateT>` is the core facet base. Its public API (`out`, `in`, `unshift`, `encoding`, `always_noconv`, `length`, `max_length`) forwards directly to protected virtual hooks.
- `codecvt<_InternT, _ExternT, _StateT>` is the primary facet template. It inherits the abstract base, stores a locale handle `_M_c_locale_codecvt`, publishes `locale::id id`, and declares virtual conversion operations plus constructors that optionally bind a C locale object.
- Explicit specializations exist for `char`/`char`, `wchar_t`/`char`, `char16_t`/`char`, `char32_t`/`char`, and when enabled `char16_t`/`char8_t` and `char32_t`/`char8_t`.
- `codecvt_byname<...>` derives from the relevant `codecvt<...>` specialization and selects behavior by locale name; the generic template recreates the underlying C locale unless the requested name is `"C"` or `"POSIX"`.
- `extern template` declarations suppress implicit instantiation for the standard facet combinations.

## Control Flow
- Client code calls facet methods such as `out` or `in` on a `codecvt` object obtained from a `locale`.
- Those public members do no conversion themselves; they immediately dispatch to `do_out`, `do_in`, `do_unshift`, and related virtual hooks implemented in specialization-specific source files.
- The generic `codecvt_byname` constructor performs the only visible control flow in this header: it compares the requested locale name against `"C"` and `"POSIX"`, destroys any inherited C-locale handle, and creates a replacement locale object when needed.
- Instantiation flow is constrained by the `extern template` section, signaling that actual code generation for common facets is centralized elsewhere in the library build rather than emitted per translation unit.

## Dependencies
- Internal headers: `bits/c++config.h` and `bits/locale_classes.h`.
- It depends on `locale::facet`, `locale::id`, `mbstate_t`, and the libstdc++ internal C-locale abstraction `__c_locale`.
- Implementations of the declared virtuals are external to this header, so the file is interface-heavy and source-light by design.

## Integration Points
- Locale-aware I/O and string conversion code use `use_facet<codecvt<...>>` / `has_facet<codecvt<...>>` to obtain these facets.
- The `messages` facet is explicitly friended by some specializations, showing integration with other locale subsystems.
- UTF-16/UTF-32 to UTF-8 conversions for standard library components depend on the specialized `codecvt` declarations here.
- Build-time explicit instantiations elsewhere in libstdc++ rely on the exact declarations and `locale::id` definitions in this header.

## Risks
- The primary template is described in-file as "generic, mostly useless"; real behavior depends on specialization-specific implementations outside this header, so reading only this file can overstate what is actually supported at runtime.
- Conversion correctness hinges on `state_type` management and partial/unshift semantics; callers that mishandle persistent state can corrupt multibyte conversion sequences.
- The by-name facet path mutates the inherited C-locale handle, so lifecycle or exception issues in the out-of-line locale creation/destruction helpers would affect all locale-specific codecvt use.
- Availability varies by configuration macros such as `_GLIBCXX_USE_WCHAR_T` and `_GLIBCXX_USE_CHAR8_T`, so ABI and feature coverage depend on the toolchain build.

## Test/Build Signals
- `#pragma GCC diagnostic ignored "-Wc++11-extensions" // extern template` shows the header is tuned for broad dialect support while still using explicit-instantiation control.
- Conditional compilation on `_GLIBCXX_USE_WCHAR_T`, `__cplusplus >= 201103L`, and `_GLIBCXX_USE_CHAR8_T` marks the supported specialization matrix.
- The `extern template` declarations are a strong build signal: link/build tests should ensure the corresponding explicit instantiations are present in the library binary, not just that headers compile.
