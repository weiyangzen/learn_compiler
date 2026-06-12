# Research: sources/linux/tools/perf/util/demangle-rust-v0.c

## Purpose
This file implements Rust symbol demangling for perf, covering both the legacy `_ZN...E` encoding and the newer Rust v0 `_R...` encoding. It is a C translation of the upstream `rustc-demangle` logic and is intended to stay close to that upstream implementation while exposing the smaller perf-facing API declared in `demangle-rust-v0.h`.

## Important APIs/data structures
- `rust_demangle_demangle()` classifies a C string as legacy, v0, or unknown Rust mangling and fills `struct demangle` with slices into the original string.
- `rust_demangle_display_demangle()` renders a previously parsed `struct demangle` into a caller-provided output buffer, with an `alternate` mode that suppresses some verbose details such as Rust hash suffixes.
- `rust_demangle_is_known()` reports whether classification found a supported Rust mangling.
- Internal `struct parser` tracks the mangled symbol, current offset, and recursion depth; `struct printer` couples parser state to output-buffer accounting.
- Internal helpers handle base-62 integers, identifiers, Punycode, UTF-8 construction, escaped legacy sequences, constants, paths, generic arguments, types, backreferences, and recursion limits.

## Control flow
`rust_demangle_demangle()` first trims LLVM ThinLTO `.llvm.<hex...>` suffixes when they match the expected shape. It then tries legacy parsing, falls back to v0 parsing, and stores either a style-specific parsed view or an unknown-style fallback. For v0, `rust_demangle_v0_demangle()` validates the `_R`, `R`, or `__R` prefix, checks ASCII-only content, and uses a parser/printer dry run to verify that a path can be parsed without producing output. Rendering dispatches by `res->style`: unknown symbols are copied back, legacy symbols are decoded element by element, and v0 symbols are printed by recursive path/type/const printers. Output routines maintain `out_len` and return `OverflowOverflow` before writing past the caller's buffer.

## Dependencies
The file depends only on standard C headers plus `demangle-rust-v0.h`. It uses perf's local copy of the Rust demangler contract, not libiberty or Rust runtime code. The implementation contains small local replacements or approximations for platform-sensitive helpers such as `memrchr()` and Unicode property checks.

## Integration points
Perf symbol display code can call `rust_demangle_demangle()` and then `rust_demangle_display_demangle()` without taking ownership of new parsed storage; the result points into the original symbol string. The style and suffix fields let higher-level symbol code preserve LLVM suffixes that are still symbol-like. The `alternate` render mode lets perf choose between verbose and compact demangled names.

## Risks
The parsed result has borrowed pointers into the input string, so freeing or mutating the input before rendering is unsafe. Demangled output can be much larger than input because of backreferences and recursive generic forms; callers need a sane maximum buffer strategy and must honor `OverflowOverflow`. The file deliberately uses simplified Unicode printability/grapheme tables, so constant string rendering may escape more characters than upstream Rust would. Recursion is bounded by `MAX_DEPTH`, which prevents runaway parsing but can turn deeply nested valid symbols into recursion-limit output.

## Test/build signals
Build coverage requires this file and `demangle-rust-v0.h` to compile in C and C++ inclusion contexts. Useful tests include known legacy names, known v0 names, unknown non-Rust names, `.llvm.` suffix handling, symbol-like suffix preservation, malformed Punycode, buffer overflow returns, and alternate-format hash elision. Because the header asks to keep the file close to upstream, diffs against the referenced `rustc-demangle` source are also a maintenance signal.
