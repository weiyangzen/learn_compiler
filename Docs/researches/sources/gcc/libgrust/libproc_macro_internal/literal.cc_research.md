# Research: sources/gcc/libgrust/libproc_macro_internal/literal.cc

## Purpose
C++ implementation of literal construction, cloning, teardown, and parsing dispatch for the proc-macro runtime.

## Important APIs/Data Structures
Implements `Literal__from_string`, `Literal::drop`, `clone`, the generic `make_literal` overloads, many typed constructors, and `LitKind` helper factories.

## Control Flow
Extern parsing converts `FFIString` to `std::string`, calls a registered literal parser via `__gccrs_proc_macro_lit_from_str_`, and populates the out-parameter; local constructors build common literal forms directly with inferred suffix strings and unknown spans.

## Dependencies
Depends on `literal.h`, `registration.h`, and standard string utilities.

## Integration Points
Integrates with the Rust bridge literal wrapper and with runtime function pointers supplied by the GCC Rust front end for actual literal parsing.

## Risks
The parser hook is indirect and defaults to `nullptr`, so bridge use before runtime initialization is dangerous; constructor formatting also simplifies some literal semantics compared with the full Rust lexer.

## Test/Build Signals
Build signals include the exported parser ABI symbol and the wide constructor surface, but there are no file-local tests.
