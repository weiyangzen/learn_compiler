# Research: sources/gcc/libgrust/rustc-lib/core/src/unicode/mod.rs

## Purpose
This is the namespace and re-export hub for libcore’s Unicode property data. It exposes the Unicode version constant, printable support submodule, and a set of generated property lookup functions used by `char` and `str` methods.

## Important APIs/Data Structures
- `pub(crate) mod printable;` exposes internal printable-character logic.
- `mod unicode_data;` holds generated Unicode tables used by the public property lookups.
- `pub const UNICODE_VERSION: (u8, u8, u8)` surfaces the Unicode version encoded by `unicode_data`.
- Re-exported property lookup functions include `Alphabetic`, `Case_Ignorable`, `Cased`, `Cc`, `Grapheme_Extend`, `Lowercase`, `N`, `Uppercase`, and `White_Space`.
- `pub use unicode_data::conversions;` exposes Unicode conversion tables/utilities.
- `derived_property` is a small compatibility submodule re-exporting `Case_Ignorable` and `Cased` for liballoc use.

## Control Flow
- No runtime algorithms are implemented here. The file wires module visibility and re-exports symbols from generated Unicode data.
- Calls into any exported property function flow directly into corresponding `unicode_data::<property>::lookup` implementations.

## Dependencies
- Depends on sibling modules `printable` and `unicode_data`.
- The public surface is almost entirely generated-data driven rather than handwritten logic.

## Integration Points
- `char` and `str` methods in libcore/libstd rely on the property lookups re-exported here.
- `printable.rs` is an internal integration point for formatting and character display decisions.
- The `UNICODE_VERSION` constant provides an externally visible signal that Unicode behavior can change as tables update.

## Risks
- Although this file is simple, it fronts behavior that intentionally changes when Unicode data is refreshed; downstream code must not assume Unicode semantics are permanently frozen.
- Public re-export names are part of internal standard-library plumbing, so renaming or moving them would ripple into multiple subsystems.

## Test/Build Signals
- Build success depends on generated `unicode_data` contents and symbol names matching these re-exports.
- The explicit docs on `UNICODE_VERSION` signal that Unicode table updates are expected maintenance events rather than breaking changes.
