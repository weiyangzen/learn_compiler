# Research: sources/linux/tools/perf/util/demangle-ocaml.c

## Purpose
`demangle-ocaml.c` converts OCaml compiler symbol names into readable module/function names. It recognizes `caml`-prefixed symbols and decodes OCaml's separator and hex-escape conventions.

## Important APIs/Data Structures
- Public API `ocaml_demangle_sym(const char *sym)` returns a newly allocated demangled string or `NULL`.
- `ocaml_is_mangled()` recognizes symbols beginning with `caml` followed by an uppercase letter.
- Demangling rules convert `__` to `.` and `$xx` hexadecimal escapes to bytes.

## Control Flow
The function first checks the `caml` prefix rule. If it matches, it allocates an output buffer no larger than the input, skips the prefix, and scans the remaining characters. Double underscores become dots, dollar-plus-two-hex sequences become decoded bytes, and all other characters are copied through.

## Dependencies
- Uses `util/string2.h` for `hex()`, Linux ctype helpers, and standard string/allocation headers.

## Integration Points
- Declared by `demangle-ocaml.h` for perf symbol formatting.
- Complements C++ and Java demanglers by handling language-specific runtime symbol names.

## Risks
- Recognition is intentionally narrow: lowercase or nonstandard `caml` symbols are ignored.
- Hex escapes decode to raw bytes, which may produce non-printable output if the input encodes them.
- The code reads lookahead characters for `_` and `$` patterns; the NUL terminator makes this safe for normal C strings, but malformed/truncated symbol memory would be unsafe like any C string parser.

## Test/Build Signals
- Test non-OCaml symbols returning `NULL`.
- Test module separators, hex escapes, and mixed ordinary characters.
