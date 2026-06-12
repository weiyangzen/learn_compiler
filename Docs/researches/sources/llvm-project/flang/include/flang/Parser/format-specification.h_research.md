# Research: sources/llvm-project/flang/include/flang/Parser/format-specification.h

## Purpose
Defines standalone data structures for parsed Fortran format specifications. The structures represent FORMAT statements and character format strings at compile time and run time without pulling in the wider compiler parser implementation.

## Important APIs/Data Structures
- `IntrinsicTypeDataEditDesc` models intrinsic data edit descriptors such as `I`, `F`, `E`, `G`, `L`, `A`, `AT`, and `D`, with optional width, digits, and exponent-width fields.
- `DerivedTypeDataEditDesc` models `DT` descriptors with a type string and integer parameter list.
- `ControlEditDesc` models control descriptors including positioning, slash, colon, sign, scale, blank interpretation, rounding, decimal mode, leading-zero modes, and newline-inhibiting extensions.
- `FormatItem` combines an optional repeat count with a variant over intrinsic descriptors, derived-type descriptors, control descriptors, character strings, or nested item lists.
- `FormatSpecification` holds top-level `items` and optional `unlimitedItems` for the Fortran unlimited-format-item form.

## Control Flow
- This header contains value types only; parsing and interpretation happen in other components.
- Constructors require explicit values and move ownership into fields, preventing accidental default construction of incomplete descriptors.
- Format nesting is represented structurally through `FormatItem` containing `std::list<FormatItem>`, so downstream walkers or interpreters recurse through the variant.

## Dependencies
- Uses `flang/Common/idioms.h` for `common::NoLvalue`/`IfNoLvalue` style constructor constraints.
- Relies only on standard containers and types: `std::optional`, `std::variant`, `std::list`, `std::string`, and fixed-width integer types.
- Intentionally avoids dependencies on the full parser, semantic analyzer, or runtime internals.

## Integration Points
- Used by parser code that recognizes Fortran 2018 format productions R1302-R1321 plus extensions such as Hollerith and newline-inhibiting descriptors.
- Included by `parse-tree-visitor.h` for traversal of format descriptors and by `dump-parse-tree.h` for naming and dumping.
- The isolation is important for Flang runtime paths that need format representations without depending on compiler-only parse-tree nodes.

## Risks
- The header models syntax but does not enforce all descriptor legality rules; parser or semantic/runtime layers must validate combinations such as required width/digit fields.
- Recursive `FormatItem` lists can represent deeply nested formats, so consumers should avoid unbounded recursive algorithms where hostile input is possible.
- Adding new Fortran format extensions requires updates across this header, visitors, dumpers, parser actions, and runtime consumers.

## Test/Build Signals
- Build signals include successful use from both compiler and runtime-facing code without introducing parser-only dependencies.
- Tests should cover intrinsic descriptors with optional fields, derived-type parameters, nested repeat groups, unlimited items, character string descriptors, and extension descriptors.
- Visitor and dump tests should confirm new descriptor kinds are traversed and printed when this model changes.
