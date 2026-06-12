# Research: sources/gcc/libiberty/cplus-dem.c

## Purpose
`cplus-dem.c` is the style-dispatch front end for demangling in `libiberty`. It chooses which language-specific demangler to invoke, tracks the current default demangling style, and implements Ada/GNAT name demangling locally.

## Important APIs/Data Structures
- Global state: `enum demangling_styles current_demangling_style = auto_demangling`.
- Dispatch table: `const struct demangler_engine libiberty_demanglers[]`, which binds style-name strings, enum values, and help text.
- Public functions:
  - `cplus_demangle_set_style`
  - `cplus_demangle_name_to_style`
  - `cplus_demangle`
  - `ada_demangle`
- External demangler hooks invoked here:
  - `rust_demangle`
  - `cplus_demangle_v3`
  - `java_demangle_v3`
  - `dlang_demangle`

## Control Flow
- `cplus_demangle_set_style` scans `libiberty_demanglers[]` and updates `current_demangling_style` only if the requested enum is known.
- `cplus_demangle_name_to_style` performs the inverse mapping from style string to enum.
- `cplus_demangle` is the main dispatcher:
  - returns a duplicate of the input when demangling is disabled,
  - injects the current style into `options` when the caller did not specify one,
  - tries Rust first because legacy Rust symbols overlap GNU v3 encodings,
  - then tries GNU v3, Java, GNAT/Ada, and D demangling depending on style flags.
- `ada_demangle` implements a standalone GNAT parser using a single pass over the input string. It strips `_ada_`, parses lowercase identifiers and encoded operator names, interprets task/stream/controlled-type special forms, handles separators and overloading markers, and falls back to angle-bracketed `<name>` output for unrecognized encodings.

## Dependencies
- Includes `config.h` when available, `safe-ctype.h`, `string.h`, optional `stdlib.h`, `demangle.h`, and `libiberty.h`.
- Depends on other demangler implementations provided elsewhere, especially `cplus_demangle_v3` from `cp-demangle.c`.
- Uses libiberty allocation helpers such as `xstrdup`, `XNEWVEC`, and `XDELETEVEC`.

## Integration Points
- This file is the public style-selection layer above `cp-demangle.c`; callers that want generic C++ demangling normally enter through `cplus_demangle`, not directly through `cplus_demangle_v3`.
- The static demangler-engine table supplies enumeration and user-facing naming information for command-line tools or libraries that expose selectable demangling styles.
- Build-time style availability and declarations come from headers and macros, while `configure.ac` influences whether the surrounding library is compiled with the needed headers and fallback declarations.

## Risks
- Dispatch order matters. The explicit Rust-before-GNU-v3 rule is there to resolve ambiguous legacy symbols; changing the order would cause behavior regressions without compile failures.
- `current_demangling_style` is a mutable global, so concurrent callers share style state unless they always pass explicit style bits in `options`.
- `ada_demangle` is a handwritten parser with many encoded special cases. Small edits can easily change fallback behavior or produce malformed punctuation in output.

## Test/Build Signals
- Useful functional signals include:
  - style round-trips via `cplus_demangle_name_to_style` and `cplus_demangle_set_style`,
  - Rust/GNU-v3 ambiguity resolution,
  - Java demangling forwarding,
  - GNAT/Ada special-form parsing and fallback `<name>` wrapping.
- A strong build signal is successful linkage against the external demangler functions referenced here, especially `cplus_demangle_v3` from the listed subset.
- Because `ada_demangle` always returns a heap string, allocation-failure handling and caller ownership are important runtime checks.
