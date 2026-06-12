# Research: sources/gcc/libgrust/libproc_macro_internal/bridge.h

## Purpose
Tiny shared header defining the availability state enum used to coordinate proc-macro bridge activation across the runtime.

## Important APIs/Data Structures
Defines `enum class BridgeState { Available, Unavailable }` inside `namespace ProcMacro`.

## Control Flow
There is no runtime control flow here; the enum is consumed by globals and probes elsewhere.

## Dependencies
Depends only on C++ language support and header inclusion in runtime sources.

## Integration Points
Integrates by giving `proc_macro.cc` and `registration.h` a common type for the global availability flag seen by Rust.

## Risks
The design is intentionally minimal; if additional states are ever needed, the two-valued model may force ABI changes across multiple components.

## Test/Build Signals
Build signals are limited to successful inclusion and consistent type use.
