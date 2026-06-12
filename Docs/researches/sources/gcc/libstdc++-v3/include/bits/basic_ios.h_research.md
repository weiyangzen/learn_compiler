# Research: sources/gcc/libstdc++-v3/include/bits/basic_ios.h

## Purpose
This header defines `std::basic_ios`, the shared stream-state base for typed input/output streams. It centralizes error-state management, tied-stream handling, locale/facet caching, fill-character behavior, and access to the underlying stream buffer.

## Important APIs/data structures
- `template<typename _Facet> inline const _Facet& __check_facet(const _Facet* __f)`
  - Throws `bad_cast` if a cached locale facet pointer is missing.
- `template<typename _CharT, typename _Traits> class basic_ios : public ios_base`
  - Core typedefs: `char_type`, `int_type`, `pos_type`, `off_type`, `traits_type`.
  - Cached facet aliases: `__ctype_type`, `__num_put_type`, `__num_get_type`.
  - Key state members:
    - `_M_tie`
    - `_M_fill`
    - `_M_fill_init`
    - `_M_streambuf`
    - `_M_ctype`
    - `_M_num_put`
    - `_M_num_get`
- Main APIs:
  - Status inspection: `operator bool`, `operator!`, `rdstate`, `good`, `eof`, `fail`, `bad`, `exceptions`.
  - Status mutation: `clear`, `setstate`, `_M_setstate`, `exceptions(iostate)`.
  - Buffer/tie management: `tie()`, `tie(...)`, `rdbuf()`, `rdbuf(...)`.
  - Formatting/localization: `copyfmt`, `fill()`, `fill(char_type)`, `imbue`, `narrow`, `widen`.
  - Lifecycle/setup helpers: public constructor, protected default constructor, `init`, `move`, `swap`, `set_rdbuf`, `_M_cache_locale`.

## Control flow
- Boolean stream tests are simple wrappers over `fail()` and `rdstate()`.
- `setstate` delegates to `clear(rdstate() | state)`.
- `_M_setstate` is the exception-aware catch-handler helper:
  - ORs in new state bits without calling `clear`.
  - Rethrows the current exception if the exception mask includes the new state.
- `exceptions(iostate)` updates the exception mask and immediately re-runs `clear` on the current state, which can trigger `ios_base::failure`.
- `fill()` lazily initializes the fill character by widening `' '` if `_M_fill_init` is false.
- `narrow` and `widen` both route through cached locale facet pointers validated by `__check_facet`.
- Move and swap helpers preserve `ios_base` state, refresh locale caches, and carefully transfer tie/fill/buffer-related members.

## Dependencies
- `<bits/functexcept.h>` for exception throw helpers.
- Locale headers: `<bits/localefwd.h>`, `<bits/locale_classes.h>`, and `<bits/locale_facets.h>`.
- `<bits/streambuf_iterator.h>` for iterator types used by num_put/num_get aliases.
- `<bits/move.h>` for swaps and move support.
- Includes `<bits/basic_ios.tcc>` at the end for out-of-line template definitions.

## Integration points
- Base class for typed stream classes such as input, output, and file streams.
- Integrates with `ios_base` for core stream flags, callback lists, locale ownership, and exception masks.
- Connects to `basic_streambuf` through `rdbuf` and initialization.
- Caches locale facets so formatted extraction/insertion code in derived stream types can avoid repeated `use_facet` lookups.

## Risks
- The class caches facet pointers; `_M_cache_locale` and locale transitions must stay consistent or `narrow`/`widen` paths can throw at use sites.
- `exceptions(iostate)` can throw immediately based on current state, which is correct but easy for callers to overlook.
- The comment on `rdbuf(basic_streambuf*)` documents a historical design problem: overload hiding in derived classes makes access awkward and potentially confusing.
- `basic_ios` does not own or destroy its stream buffer, so lifetime mistakes in derived streams or callers can leave dangling `rdbuf` pointers.

## Test/build signals
- C++20 adds a `static_assert` tying `_CharT` to `typename _Traits::char_type`, which is a strong compile-time correctness check.
- The header is structurally split with definitions in `basic_ios.tcc`, so successful template instantiation depends on both files staying aligned.
- Exception behavior and locale facet availability are core runtime signals, but no direct tests are embedded here.
- Build validation mainly comes from compiling stream classes that instantiate `basic_ios` across character and traits combinations.
