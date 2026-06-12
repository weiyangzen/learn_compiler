# Research: sources/gcc/libiberty/rust-demangle.c

## Purpose
This file implements libiberty's Rust symbol demangler for both legacy `_ZN...E` symbols and the modern Rust v0 `_R...` scheme. It exposes a callback-based printer and a convenience allocator-based wrapper so GCC/binutils-style tooling can turn mangled Rust symbols into readable paths, types, generics, trait objects, and constants.

## Important APIs and Data Structures
`struct rust_demangler` is the central parser state. It holds the input pointer and length, callback target, current parse offset, error/skipping/verbosity flags, mangling version, recursion counter, and `bound_lifetime_depth` for v0 lifetime decoding.

Key parsing helpers:
- `peek`, `eat`, and `next` implement single-character stream access with bounds/error handling.
- `parse_integer_62`, `parse_opt_integer_62`, `parse_disambiguator`, `parse_hex_nibbles`, and `parse_ident` decode the compact v0 encodings.
- `struct rust_mangled_ident` splits an identifier into ASCII and optional punycode portions.

Key rendering helpers:
- `print_ident`, `print_uint64`, `print_uint64_hex`, `print_str`, and punycode/lifetime printers emit through the callback.
- `basic_type` maps single-character Rust type codes to language names.

External entry points:
- `rust_demangle_callback(const char *mangled, int options, demangle_callbackref callback, void *opaque)` validates the symbol, selects the mangling version, parses it, and streams the demangled text.
- `rust_demangle(const char *mangled, int options)` accumulates callback output into a growable buffer and returns a heap string or `NULL`.

## Control Flow
`rust_demangle_callback` initializes `struct rust_demangler`, strips the `_R` or `_ZN` prefix, validates the remaining character set, and splits into two parsing modes.

Legacy flow:
- Scan identifiers with `parse_ident`.
- Verify the terminal hash segment shape.
- Reset parser state for a second pass.
- Print segments joined by `::`, optionally suppressing the final hash in non-verbose mode.

v0 flow:
- Call `demangle_path` on the root path.
- Optionally skip the instantiating-crate suffix.
- Require full consumption of the parsed symbol.

The recursive descent is spread across `demangle_path`, `demangle_type`, `demangle_generic_arg`, `demangle_binder`, `demangle_dyn_trait`, and constant printers. These decode namespaces, impl paths, backreferences, references/pointers, tuples, function types, arrays, trait objects, lifetimes, generic arguments, and const values.

Punycode decoding is handled locally: the parser splits the ASCII and encoded suffix, reconstructs code points, rewrites them into UTF-8, and then prints the identifier.

## Dependencies
- Includes `safe-ctype.h` and uses `ISDIGIT`, `ISLOWER`, `ISUPPER`, and `ISALNUM` for locale-stable classification.
- Uses `<demangle.h>` for the callback type and option flags such as `DMGL_NO_RECURSE_LIMIT`.
- Uses `libiberty.h` allocation helpers indirectly alongside libc allocation/string routines.

## Integration Points
- Designed to plug into libiberty/binutils demangling infrastructure through `rust_demangle_callback`.
- The callback API lets callers stream output directly into diagnostics, symbol printers, or pretty-printers without forcing a temporary string allocation.
- The string-returning `rust_demangle` wrapper supports higher-level callers that want a heap-owned final string.

## Risks
- The parser is intentionally recursive. It mitigates stack exhaustion with `RUST_MAX_RECURSION_COUNT` unless `DMGL_NO_RECURSE_LIMIT` disables the guard.
- Crafted symbols can stress allocation paths via punycode expansion, nested types, or large binder counts; the file includes explicit overflow and size checks and caps bound lifetimes at 1024.
- Backreference handling repositions `rdm->next`; malformed offsets can poison parse state and are treated as hard parse failures.
- Legacy-mode symbol detection is heuristic enough that the early hash-shape check is important to avoid misidentifying unrelated C++-style names as Rust.

## Test and Build Signals
- The file is heavily portability-gated with `HAVE_CONFIG_H` and fallback libc declarations.
- It has explicit overflow/error checks in integer parsing, punycode buffer growth, and recursion accounting, which suggests it is security-hardened code expected to process untrusted symbol strings.
- `DMGL_NO_RECURSE_LIMIT` is a visible build/runtime contract for callers that want exact behavior over safety limits.
- There are no self-tests in the file; confidence signals come from defensive checks and the clear split between legacy and v0 parsing paths.
