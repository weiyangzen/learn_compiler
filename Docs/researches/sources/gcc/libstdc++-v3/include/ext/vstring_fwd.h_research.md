# Research: sources/gcc/libstdc++-v3/include/ext/vstring_fwd.h

## Purpose
This header is the forward-declaration and alias layer for GNU libstdc++'s versatile string extension. It declares the storage-policy base classes, the primary `__versa_string` template, and a family of typedefs that select either small-string-optimization or reference-counted backing for narrow and wide character variants.

## Important APIs/data structures
- `__sso_string_base<_CharT, _Traits, _Alloc>` and `__rc_string_base<_CharT, _Traits, _Alloc>` are declared as storage-policy bases that `__versa_string` can inherit from later.
- `template<typename _CharT, typename _Traits, typename _Alloc, template <typename, typename, typename> class _Base> class __versa_string;` is the central forward declaration. The `_Base` template parameter defaults to `__sso_string_base`.
- Alias families expose concrete extension types: `__vstring`, `__sso_string`, `__rc_string`, `__wvstring`, `__wsso_string`, `__wrc_string`, and under C++11+ the UTF-16/UTF-32 forms `__u16vstring`, `__u16sso_string`, `__u16rc_string`, `__u32vstring`, `__u32sso_string`, `__u32rc_string`.
- Default traits and allocator choices come from `std::char_traits<_CharT>` and `std::allocator<_CharT>`, so callers usually select only the character type and optionally the storage policy.

## Control flow
This file has no runtime behavior. Its only branching is compile-time:
- It includes hosted-library prerequisites and basic config/traits/allocator headers.
- It conditionally declares the UTF-16 and UTF-32 aliases when `__cplusplus >= 201103L`.
- It leaves all implementation details to later headers, especially `ext/vstring.h`, `ext/sso_string_base.h`, and `ext/rc_string_base.h`.

## Dependencies
- `bits/requires_hosted.h` gates the extension to hosted environments.
- `bits/c++config.h` provides namespace/versioning and visibility macros.
- `bits/char_traits.h` and `bits/allocator.h` supply default template arguments used by the aliases and primary template declaration.

## Integration points
- `ext/vstring_util.h` consumes these declarations to build iterator and allocator helper types without needing full string definitions first.
- `ext/vstring.h` provides the actual `__versa_string` class definition matching these declarations.
- Other GNU extension code can choose between SSO and RC semantics just by selecting the alias or explicit `_Base` policy.

## Risks
- This is an internal header despite being installed; external consumers depending on these names are tying themselves to GNU extension ABI and implementation choices.
- The typedef surface bakes in the existence of two storage strategies. Any future policy changes would ripple through extension users and companion headers.
- C++ version guards mean alias availability differs by language mode; code using UTF-16/32 aliases is not portable to pre-C++11 builds.

## Test/build signals
- The header is lightweight and should compile wherever hosted libstdc++ extension headers are enabled.
- The main build signal is successful type resolution from downstream headers; failures here would appear as missing-type or template-arity errors in `ext/vstring_util.h` or `ext/vstring.h`.
- There are no local assertions or tests in the file, so validation is indirect through consumers instantiating the declared aliases.
