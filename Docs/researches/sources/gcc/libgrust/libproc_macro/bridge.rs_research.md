# Research: sources/gcc/libgrust/libproc_macro/bridge.rs

## Purpose
Top-level Rust bridge module that exposes submodules for proc-macro FFI types and a single availability probe into the C++ runtime.

## Important APIs/Data Structures
Reexports bridge submodules for strings, groups, identifiers, literals, punctuation, spans, and token streams; declares `bridge__is_available` and wraps it in safe Rust `is_available()`.

## Control Flow
Control flow is minimal: callers ask `is_available`, which performs a direct extern call into the runtime bridge state.

## Dependencies
Depends on the sibling bridge modules and an extern symbol provided by the internal C++ library.

## Integration Points
Integrates the public Rust `proc_macro` crate with the C++ runtime by centralizing availability detection.

## Risks
If the exported symbol name or calling convention diverges from the C++ side, the entire proc-macro runtime availability check fails very early.

## Test/Build Signals
Build signals are the extern declaration and module graph; there are no tests in this file.
