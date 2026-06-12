# Research: sources/gcc/libgrust/libproc_macro/bridge/span.rs

## Purpose
Minimal Rust bridge span type used because GCC Rust does not yet expose the full unstable Rust source-location API expected by upstream `proc_macro`.

## Important APIs/Data Structures
Defines `Span { location: u32 }` plus placeholder methods `call_site`, `mixed_site`, `resolved_at`, `located_at`, and `source_text`.

## Control Flow
All methods currently return default or `None`, so the control flow is effectively a stubbed API surface rather than a real span engine.

## Dependencies
Depends only on standard derives and the outer bridge/public wrapper contracts.

## Integration Points
Integrates as the span payload for identifiers, groups, punctuation, literals, and token trees throughout the proc-macro stack.

## Risks
This file intentionally underimplements hygiene and source text support; any consumer expecting real span semantics will get placeholder data, which limits diagnostics and macro correctness.

## Test/Build Signals
Build signals are weak because the file compiles through simple defaults; there are no tests to pin expected future semantics.
