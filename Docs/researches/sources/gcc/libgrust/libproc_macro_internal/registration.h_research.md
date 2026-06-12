# Research: sources/gcc/libgrust/libproc_macro_internal/registration.h

## Purpose
Shared header that declares the function-pointer hooks and globals used to connect proc-macro string parsing and bridge availability to the GCC Rust front end.

## Important APIs/Data Structures
Defines `ts_from_str_fn_t`, `lit_from_str_fn_t`, and the extern globals `__gccrs_proc_macro_ts_from_str_`, `__gccrs_proc_macro_lit_from_str_`, and `__gccrs_proc_macro_is_available_`.

## Control Flow
Runtime control flow elsewhere calls through these globals after the front end initializes them; this header just fixes their types and linkage.

## Dependencies
Depends on `tokenstream.h`, `literal.h`, `bridge.h`, and `<string>`.

## Integration Points
Integrates the otherwise standalone bridge library with front-end supplied parsing routines and activation state.

## Risks
Null globals are the key risk; the header reflects a mutable global-hook design that is simple but vulnerable to initialization-order bugs and hard-to-test implicit coupling.

## Test/Build Signals
Build signals are the cross-module global declarations; no tests or guards are defined here.
