# Research: sources/gcc/libgrust/rustc-lib/core/src/num/shells/int_macros.rs

## Purpose
This file defines the small macro layer used by the numeric shell modules under `num/shells`. Its job is to generate deprecated-style module constants (`MIN`, `MAX`) for integer modules without re-implementing per-type boilerplate.

## Important APIs/Data Structures
- `doc_comment!` injects assembled documentation strings into generated items.
- `int_module!` supports:
  - `int_module!($T)` for default `rust1` stability
  - `int_module!($T, #[$attr])` for custom stability metadata
- Macro expansion emits:
  - `pub const MIN: $T = $T::MIN`
  - `pub const MAX: $T = $T::MAX`

## Control Flow
- Pure macro expansion; there is no runtime behavior.
- The two-arm `int_module!` macro either uses a default stability attribute or forwards an explicit one, then emits constant items with generated documentation examples.

## Dependencies
- Relies only on primitive integer associated constants and Rust macro/documentation machinery.

## Integration Points
- Consumed by every file in `num/shells/` in this work item, including `i*`, `u*`, `isize`, and `usize`.
- Keeps shell modules synchronized semantically with primitive inherent constants defined elsewhere in `core`.

## Risks
- Because every shell module expands from this macro, even a tiny edit changes all shell docs and constant definitions.
- The macro must preserve accurate documentation links to primitive pages; stale paths or names would replicate everywhere.
- Stability annotations are part of the generated public API and must match each shell’s intended history.

## Test/Build Signals
- Expansion errors would break many shell modules at once, making this macro easy to detect in builds.
- Generated documentation examples for `MIN` and `MAX` are the main behavioral signal.
