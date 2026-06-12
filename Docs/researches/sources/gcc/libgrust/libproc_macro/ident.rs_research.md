# Research: sources/gcc/libgrust/libproc_macro/ident.rs

## Purpose
Public `proc_macro::Ident` wrapper that forwards identifier construction and span access to the bridge layer.

## Important APIs/Data Structures
Defines `Ident(pub(crate) bridge::ident::Ident)` and methods `new`, `new_raw`, `span`, and `set_span`, plus formatting traits.

## Control Flow
Control flow is direct forwarding: constructors call the bridge, accessors wrap or unwrap spans, and formatting delegates to the bridge display implementation.

## Dependencies
Depends on `bridge`, public `Span`, and standard formatting.

## Integration Points
Integrates with token streams, literals, and external macro code through the public crate interface.

## Risks
Correctness depends on bridge-side validation and storage semantics, so bugs in the C++ runtime leak directly into the public API without local guards.

## Test/Build Signals
Build signals are just the wrapper surface; there are no dedicated tests here.
