# Research: sources/gcc/libgrust/libproc_macro_internal/proc_macro.cc

## Purpose
Core C++ runtime glue for packaging procedural macro registrations and exposing whether the proc-macro bridge has been activated.

## Important APIs/Data Structures
Implements `Procmacro::make_derive`, `make_attribute`, `make_bang`, the extern `bridge_is_available` probe, and defines the global registration function pointers and availability state.

## Control Flow
Factory methods populate the tagged union payload for each macro kind, while `bridge_is_available` checks the global `__gccrs_proc_macro_is_available_` enum value; globals default to `nullptr` and `Unavailable`.

## Dependencies
Depends on `proc_macro.h`, `bridge.h`, and the registration types declared elsewhere.

## Integration Points
Integrates the runtime with the Rust `bridge::is_available` check and with GCC Rust’s macro-registration machinery via shared globals.

## Risks
The file relies on process-global mutable state, so initialization ordering is critical; calling parse hooks before the front end installs them would dereference null function pointers.

## Test/Build Signals
Build signals are the exported availability symbol and defined global hook storage; there are no tests or synchronization mechanisms.
