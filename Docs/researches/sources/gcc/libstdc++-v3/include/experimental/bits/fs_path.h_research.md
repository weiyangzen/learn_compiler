# Research: sources/gcc/libstdc++-v3/include/experimental/bits/fs_path.h

## Purpose

This header provides the experimental Filesystem TS `std::experimental::filesystem::path` type and its closely related support types. It centralizes path construction, encoding conversion, component splitting, comparison, iteration, streaming, UTF-8 helpers, and the `filesystem_error` exception used by the experimental filesystem layer.

## Important APIs and Data Structures

- `class path`
  - Stores the native pathname in `_M_pathname`.
  - Tracks parsed components in `_M_cmpts` when `_M_type == _Type::_Multi`.
  - Exposes construction from strings, iterators, locale-aware narrow strings, and UTF-8 helpers.
  - Provides append/concat APIs (`operator/=`, `append`, `operator+=`, `concat`), decomposition APIs (`root_name`, `parent_path`, `filename`, `stem`, `extension`), format conversion APIs (`string`, `wstring`, `u8string`, `generic_string`, etc.), and iterators over path components.
- `enum class _Type`
  - Distinguishes a multi-component parsed path from single synthetic components such as `_Root_name`, `_Root_dir`, and `_Filename`.
- `struct path::_Cmpt`
  - Internal component node derived from `path`, carrying `_M_pos` to remember source offsets.
- `class path::iterator`
  - Bidirectional iterator over `path` components. It either walks `_M_cmpts` or treats a non-`_Multi` path as a single element.
- `class filesystem_error`
  - Extends `std::system_error`, storing up to two `path` objects and a precomputed `_M_what` string.
- `namespace __detail`
  - Contains SFINAE traits used to decide whether a source type can construct a `path`, helpers for range begin/end extraction, and character-type filters.
- `template<typename _CharT> struct path::_Cvt`
  - Character conversion backend for converting source encodings into the native `path::string_type`.

## Control Flow

- Construction is front-loaded through conversion helpers:
  - Source constructors call `_S_convert` or `_S_convert_loc`.
  - After conversion, `_M_split_cmpts()` reparses the normalized native string into logical components.
- Mutation APIs preserve the same invariant:
  - `clear`, `operator+=`, `append`, and `_M_append` all rebuild component metadata via `_M_split_cmpts()`.
  - `_M_append` inserts `preferred_separator` only when neither side already provides a directory separator.
- Encoding conversion is dispatched by source character type and platform:
  - On Windows, native storage is `wchar_t` and conversions assume UTF-16 semantics.
  - On non-Windows targets, native storage is `char` and wide or UTF code-unit strings are converted through codecvt-based UTF-8 bridges.
  - Failed conversions abort by throwing `filesystem_error` with `errc::illegal_byte_sequence`.
- Generic string generation iterates over parsed components instead of blindly rewriting the native string:
  - `generic_string` rebuilds output using `/`, preserving root-directory semantics and inserting separators only between filename components.
- Iterator behavior depends on representation:
  - `_Multi` paths walk `_M_cmpts`.
  - Single-component paths use `_M_at_end` as a two-state cursor.
- Comparison and relational operators are funneled through `compare`, and `operator<` / `operator==` are intentionally defined after `path::iterator` is complete to avoid range-related overload resolution issues noted in the comments.

## Dependencies

- Standard/library headers: `<utility>`, `<type_traits>`, `<vector>`, `<locale>`, `<iosfwd>`, `<codecvt>`, `<system_error>`, `<bits/stl_algobase.h>`, `<bits/quoted_string.h>`, `<bits/locale_conv.h>`, and `<experimental/string_view>` in C++14 mode.
- Platform dependency:
  - `_GLIBCXX_FILESYSTEM_IS_WINDOWS` switches native `value_type`, separator rules, path absoluteness semantics, and conversion code paths.
- Internal helpers:
  - Uses libstdc++ internals such as `__or_`, `__and_`, `__detail::_Quoted_string`, `__str_codecvt_in_all`, `__str_codecvt_out_all`, and namespace/version macros.

## Integration Points

- Intended public entry point is `experimental/filesystem`; this file is the internal implementation backing that header.
- `filesystem_error` is the common error carrier for conversion failures and likely for higher filesystem operations that need to report path context.
- Stream operators integrate `path` with iostreams through quoted-string formatting.
- `u8path` provides a bridge from UTF-8 input into native path storage and is a key interop point for callers dealing with encoded text rather than native path strings.
- The decomposition and iterator APIs let higher filesystem algorithms reason about path structure without reparsing raw text themselves.

## Risks

- Encoding assumptions are explicit and narrow:
  - Windows code assumes native `wchar_t` paths behave as UTF-16.
  - Non-Windows conversion logic assumes native narrow path storage is UTF-8.
  - The comments note these assumptions and they can be wrong on unusual environments.
- The implementation relies on deprecated or fragile conversion facilities:
  - `std::codecvt`-based conversions are historically awkward and platform-sensitive.
- Parsing correctness is concentrated in private helpers not defined in this header excerpt:
  - `_M_split_cmpts`, `_M_find_extension`, trimming, and root parsing determine most path semantics, so downstream behavior depends heavily on those out-of-line definitions.
- Locale-aware constructors only accept narrow `char` sources; mixed or lossy locale conversions can fail or produce surprising native strings.
- Array and iterator overload sets are heavily SFINAE-driven; small type-trait mistakes would change which constructors participate in overload resolution.

## Test/Build Signals

- The header is gated behind `__cplusplus >= 201103L`, with extra `basic_string_view` support in C++14 and above.
- Many APIs are inline templates or inline member definitions, so build breakage from signature or trait changes would surface quickly at compile time.
- Separate code paths exist for:
  - Windows vs. non-Windows native path representation.
  - `char8_t` enabled vs. disabled builds.
  - C++14 string-view support vs. earlier C++11 mode.
- The explicit diagnostic pragmas around `if constexpr` indicate the file is written to straddle language-version and compiler-warning boundaries, which is a signal that compatibility builds are important for this header.
