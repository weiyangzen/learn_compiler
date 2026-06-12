# Research: sources/linux/tools/perf/util/demangle-rust-v0.h

## Purpose
This header declares perf's Rust demangling interface and documents the borrowed-slice lifetime model used by the C translation of `rustc-demangle`.

## Important APIs/data structures
- `enum demangle_style` distinguishes unknown, legacy, and v0 Rust mangling.
- `struct demangle` stores parsed metadata: style, mangled slice, legacy element count, original symbol slice, and printable suffix slice.
- `overflow_status` reports whether display rendering fit the provided output buffer.
- `rust_demangle_demangle()` parses/classifies a symbol.
- `rust_demangle_display_demangle()` renders a parsed symbol into a caller-provided buffer.
- `rust_demangle_is_known()` tests whether the parse recognized a Rust style.
- `OVERFLOW_MARGIN` defines extra buffer slack required by the implementation before it reports success.

## Control flow
Callers first allocate a `struct demangle`, pass a stable input string to `rust_demangle_demangle()`, then inspect the style with `rust_demangle_is_known()` or directly render with `rust_demangle_display_demangle()`. The render function writes a NUL-terminated string only when it returns `OverflowOk`; otherwise the caller should retry with a larger buffer or fall back to the original name.

## Dependencies
The header uses `<stddef.h>` and `bool` in prototypes, so compilation units including it need `stdbool.h` available before or through their build context. It has an `extern "C"` guard for C++ consumers and compiler-specific `warn_unused_result` decoration for display overflow handling.

## Integration points
This is the narrow boundary between perf symbol formatting and the Rust demangler implementation. Any perf code using demangling should treat `struct demangle` as an intermediate view, not an owned copy of the symbol. The license and comments also integrate with upstream Rust maintenance expectations.

## Risks
The most important API risk is lifetime: `struct demangle` contains pointers into the input string. Another risk is misuse of `rust_demangle_display_demangle()` return values; ignoring `OverflowOverflow` can produce truncated or unterminated output assumptions. The header comments mention complexity can be exponential in output size, so unbounded caller allocation would be dangerous on hostile symbols.

## Test/build signals
Compile checks should cover both C and C++ inclusion. API tests should verify unknown style behavior, alternate rendering, overflow handling below `OVERFLOW_MARGIN`, and correct preservation of suffix metadata. Static analysis should flag ignored return values where `DEMANGLE_NODISCARD` is active.
