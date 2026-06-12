# Research: sources/gcc/libgrust/libproc_macro/group.rs

## Purpose
Public `proc_macro::Group` wrapper that exposes delimited token streams while delegating storage to the bridge layer.

## Important APIs/Data Structures
Defines the public `Delimiter` enum and the tuple wrapper `Group(pub(crate) bridge::group::Group)` with constructors and accessors.

## Control Flow
Public methods mostly forward to the bridge object for delimiter, inner stream, span queries, and span mutation, while `Display` and `Debug` also delegate.

## Dependencies
Depends on the private `bridge` module, public `Span`, and public `TokenStream` wrappers.

## Integration Points
Integrates the low-level bridge representation into the stable-facing Rust API expected by procedural macros.

## Risks
Because the bridge span setter is a no-op, public `set_span`, `span_open`, and `span_close` currently provide a much weaker contract than upstream proc-macro users may expect.

## Test/Build Signals
Build signals are the straightforward wrapper methods and trait impls; there are no tests or compile-time assertions in the file.
