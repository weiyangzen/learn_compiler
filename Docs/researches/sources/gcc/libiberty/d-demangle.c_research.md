# Research: sources/gcc/libiberty/d-demangle.c

## Purpose
Implements libiberty's D-language demangler. It turns `_D...` mangled symbols into readable declarations, template instances, values, and artificial symbol names.

## Important APIs/Data Structures
`dlang_demangle` is the only exported entry point. Internal state is carried by `struct dlang_info` for source/back-reference tracking and by a local `string` builder that grows with `XNEWVEC`/`XRESIZEVEC`.

## Control Flow
`dlang_demangle` validates the `_D` prefix, initializes `dlang_info`, then calls `dlang_parse_mangle`. Parsing fans out through qualified names, function types, template arguments, values, and back-references; malformed input usually returns `NULL` and abandons the partially built string.

## Dependencies
Uses `safe-ctype.h` for classification, `demangle.h`/`libiberty.h` for API and allocation helpers, and standard string/memory routines. It relies heavily on compile-time configuration macros for headers and integer limits.

## Integration Points
This file plugs into libiberty's demangling layer and returns a heap-allocated demangled string for callers that want D symbol pretty-printing in diagnostics, debuggers, or binary utilities.

## Risks
The parser is hand-written and highly stateful, so malformed mangles, recursive back-references, and edge-case template/value encodings are the main correctness risk. It also does a large amount of string copying/prepending, which can be expensive on long symbols.

## Test/Build Signals
There is no local self-test in this file; confidence comes from successful libiberty integration and external demangler test suites. Build behavior depends on `config.h` feature macros and the libiberty allocation helpers being available.
