# Research: sources/gcc/libstdc++-v3/config/abi/compatibility.h

## Purpose

`config/abi/compatibility.h` is an internal ABI-compatibility header used to declare symbol-version aliases for older libstdc++ entry points. Its job is not to implement behavior, but to map current internal symbol spellings back onto historical exported names so binaries built against older GCC/libstdc++ releases can still resolve the expected symbols from newer shared libraries.

## Important APIs / Data Structures

- `_GLIBCXX_APPLY_SYMVER(new_symbol, old_symbol)`: required macro contract supplied by the includer. The header refuses to compile unless this macro is defined, making the includer responsible for choosing the concrete mechanism used to emit versioned aliases.
- Feature/ABI guard macros:
  - `_GLIBCXX_USE_WCHAR_T`
  - `_GLIBCXX_SIZE_T_IS_UINT`
  - `_GLIBCXX_PTRDIFF_T_IS_INT`
- Symbol alias inventory grouped by historical release comments:
  - `gcc-3.4.4` compatibility aliases for `istreambuf_iterator` pre-increment symbols
  - `gcc-4.0.0` compatibility aliases for string internals, stream `is_open`, `ignore`, and `char_traits::eq`

There are no C++ classes or runtime data structures here. The file’s effective data structure is a curated table of mangled-name pairs, encoded as repeated `_GLIBCXX_APPLY_SYMVER` invocations inside anonymous namespaces.

## Control Flow

Control flow is entirely preprocessor-driven:

- The header first enforces a hard prerequisite with `#ifndef _GLIBCXX_APPLY_SYMVER` / `#error`.
- It then emits one anonymous-namespace block for the older `gcc-3.4.4` alias set and another for the larger `gcc-4.0.0` alias set.
- Within each block, conditional compilation selects the correct mangled alias variant based on target ABI properties:
  - `_GLIBCXX_USE_WCHAR_T` gates wide-character aliases.
  - `_GLIBCXX_SIZE_T_IS_UINT` selects between `unsigned int` and `size_t`/`unsigned long`-style manglings for string helper routines and `_Rep` methods.
  - `_GLIBCXX_PTRDIFF_T_IS_INT` chooses the correct `ignore` overload mangling for `ptrdiff_t`.

There is no runtime branching. Every decision is resolved during preprocessing and compilation, and the generated object file will contain only the aliases appropriate for the current target ABI and enabled wide-character support.

## Dependencies

- Must be included only from internal libstdc++ ABI/versioning sources that define `_GLIBCXX_APPLY_SYMVER` first.
- Consumes ABI-detection macros produced earlier by configure-time probes in `acinclude.m4`, especially:
  - `_GLIBCXX_SIZE_T_IS_UINT`
  - `_GLIBCXX_PTRDIFF_T_IS_INT`
- Depends on `_GLIBCXX_USE_WCHAR_T`, which is controlled by the library’s configuration and target support for `wchar_t`.
- Assumes a toolchain and assembler/linker path capable of honoring whatever `_GLIBCXX_APPLY_SYMVER` expands to, typically symbol-version directives or equivalent aliasing support.

## Integration Points

- Directly tied to the symbol-versioning configuration path in `acinclude.m4`, especially `GLIBCXX_ENABLE_SYMVERS`, which determines whether symbol versioning is enabled and whether assembler support such as `.symver` is available.
- Works with ABI compatibility source files under `config/abi/` or `src/compatibility.cc`, which include this header to materialize the compatibility aliases into the shared library build.
- Encodes assumptions about historical libstdc++ ABI surface:
  - old mangled names for `std::string` internals
  - stream member functions
  - `wchar_t` parallel symbols when enabled

This makes it part of the exported shared-library compatibility layer rather than a normal internal implementation header.

## Risks

- Extremely high ABI sensitivity: any incorrect mangled name, missing alias, or wrong conditional branch can break compatibility with previously shipped binaries.
- The file uses raw mangled names instead of type-safe declarations. That is necessary for ABI work, but it makes review harder and increases the chance of silent mistakes.
- Configure-time ABI probes must stay correct. If `_GLIBCXX_SIZE_T_IS_UINT` or `_GLIBCXX_PTRDIFF_T_IS_INT` are misdetected for a target, the header can emit aliases for the wrong mangling family.
- The header only works in the context of a supporting build pipeline. Including it directly or without `_GLIBCXX_APPLY_SYMVER` is intentionally rejected.

## Test / Build Signals

- Positive signals:
  - The compatibility translation unit that includes this header compiles with `_GLIBCXX_APPLY_SYMVER` defined.
  - Shared-library symbol tables show the expected legacy symbols and versions after build.
  - ABI regression tests or symbol-map checks confirm older binaries continue to link and load.
- Negative signals:
  - Immediate compile failure with `must define _GLIBCXX_APPLY_SYMVER before including __FILE__`.
  - Link or assembler failures if the symbol-versioning backend does not support the alias mechanism selected by the includer.
  - Runtime or link-time compatibility regressions for older applications expecting the `gcc-3.4.4` or `gcc-4.0.0` symbol spellings.
- Practical validation:
  - Inspect exported symbols with `nm -D`, `objdump -T`, or equivalent after any edit.
  - Pair any modification with ABI comparison tooling, not only a successful compile.
