# Research: sources/gcc/libstdc++-v3/include/bits/locale_classes.h

## Purpose
This header defines the core locale object model for libstdc++: `std::locale`, the facet base class, facet identifiers, the shared implementation object, and the `collate`/`collate_byname` facets for locale-aware string comparison.

## Important APIs/data structures
- `locale` is the public handle type. It stores a shared `_Impl*` and exposes construction from names, categories, other locales, or injected facets.
- Locale categories (`ctype`, `numeric`, `collate`, `time`, `monetary`, `messages`, `all`) are represented as bitmasks.
- `locale::facet` is the reference-counted base for all locale facets and wraps underlying C locale handles for the classic locale.
- `locale::id` provides each facet type a unique index used for lookup inside the implementation arrays.
- `locale::_Impl` owns facet arrays, cache arrays, category names, and refcounting; it is the real storage shared by copied locales.
- `collate<_CharT>` and `collate_byname<_CharT>` implement locale-aware string compare/transform/hash operations on top of the locale framework.

## Control flow
- Most `locale` copies are cheap because they share `_Impl` and use reference counting for lifetime management.
- Global/classic locale initialization is guarded by one-time static setup through `_S_initialize` and `_S_initialize_once`.
- Category-combining constructors call internal coalescing/replacement helpers to merge selected facets from one locale source into another.
- `locale::operator==` can succeed by pointer identity, copy-sharing, or matching locale names depending on implementation state.
- `facet` and `_Impl` both use atomic reference-count helpers; `_M_remove_reference` destroys the object when the count drops to the final owner.
- `_Impl` installs/replaces facets and caches by facet `id` index, expanding internal storage through `_M_init_extra` as needed.
- `collate::compare`, `transform`, and `hash` are thin public wrappers that dispatch to virtual `do_*` hooks; `collate_byname` constructor swaps in a named C locale unless the requested name is `"C"` or `"POSIX"`.

## Dependencies
- `<bits/functexcept.h>`, `<bits/localefwd.h>`, and `<string>` support exceptions, forward declarations, and locale naming.
- `<ext/atomicity.h>` provides atomic refcount operations.
- Optional `<text_encoding>` integration is enabled behind `__glibcxx_text_encoding`.
- The header includes `<bits/locale_classes.tcc>` at the end for template/member definitions not kept inline here.

## Integration points
- Every locale-sensitive standard library facility ultimately depends on these classes for facet storage and lookup.
- Stream locales, string collation, numeric formatting/parsing, time formatting, monetary formatting, and message handling all integrate through `locale` and facet IDs managed here.
- The global locale path bridges C++ locale objects with the underlying C library locale names.
- User-defined facets plug in by deriving from `locale::facet` and providing a static `locale::id`.

## Risks
- Manual reference counting across both facets and implementations makes lifetime errors possible if install/remove paths drift.
- The implementation mixes C locale handles and C++ facet objects, so mismatches in cloning or destruction can leak system locale resources.
- Locale naming/category replacement logic is spread across helpers and array tables; mistakes can create partially named or semantically inconsistent composite locales.
- `collate_byname` performs runtime locale creation from string names, so platform locale availability directly affects behavior.

## Test/build signals
- Locale-heavy components throughout libstdc++ compile against this header, giving broad compile coverage.
- Strong runtime coverage should include global locale replacement, facet injection, reference-count behavior, named locale construction failures, category composition, `has_facet`/`use_facet`, and `collate` compare/transform/hash semantics.
- Conditional `text_encoding` support and included `.tcc` definitions imply tests should cover both feature-enabled and feature-disabled builds.
