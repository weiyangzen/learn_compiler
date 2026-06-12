# Research: sources/gcc/libgrust/libproc_macro/span.rs

## Purpose
Public wrapper around the placeholder bridge span type, exposing the subset of proc-macro span APIs currently wired for GCC Rust.

## Important APIs/Data Structures
Defines `Span(pub(crate) bridge::span::Span)` and forwards `call_site`, `mixed_site`, `resolved_at`, `located_at`, and `source_text`.

## Control Flow
Every method simply wraps a bridge call, so effective behavior is determined entirely by the stubbed bridge implementation.

## Dependencies
Depends on the bridge span module and standard formatting.

## Integration Points
Integrates as the span type shared across all public proc-macro token wrappers.

## Risks
Because the underlying bridge returns defaults, public span operations currently satisfy type-level API expectations without delivering meaningful hygiene or source-text behavior.

## Test/Build Signals
Build signals are only that the wrapper compiles and exposes the expected methods; there are no conformance tests here.
