# Research: sources/libabigail/include/abg-reporter.h

Source group: `group-004733-3ab3865ca954`
Grouped report: `Docs/researches/groups/group-004733-3ab3865ca954_research.md`

## `sources/libabigail/include/abg-reporter.h`
Purpose: declares the reporting interface for libabigail’s diff engine. It separates diff computation from presentation, with polymorphic reporters emitting human-readable output to `std::ostream`.

Important symbols/configuration:
- `comparison::reporter_base` is the abstract API. It has `diff_to_be_reported`, `diff_has_net_changes`, and a large overload set of `report(...)` methods for each diff node type.
- `default_reporter` is the main concrete reporter. It adds helper routines for typedef, qualified type, reference, pointer-to-member, and function-type local-change reporting.
- `leaf_reporter` specializes `default_reporter` to emit only leaf changes, overriding filtering and several `report(...)` methods.
- Typedefs `reporter_base_sptr` and `default_reporter_sptr` standardize shared ownership.

Dependencies:
- Depends only on forward declarations of diff types and STL I/O/string/memory in this header.
- Concrete behavior depends on the diff hierarchy elsewhere in `comparison`.

Integration role:
- This is the output boundary for ABI diff results. Tools like `abidiff` likely choose one reporter strategy and pass the diff tree through it.
- The overload-per-diff-type design implies static dispatch at the interface edge but dynamic dispatch on reporter implementation.

Risks:
- API surface is wide; adding a new diff node type requires synchronized interface updates across `reporter_base`, `default_reporter`, and `leaf_reporter`.
- No `override` keywords, so signature drift would be easier to miss in older compiler modes.
- The reporting contract is stream-oriented and side-effectful; testing likely needs golden-output comparisons.

Study notes:
- Read this together with diff node definitions and reporter implementations to understand traversal/report order.
- `diff_to_be_reported` versus `diff_has_net_changes` is the key filtering split: node-level suppression vs corpus-level “meaningful change” determination.
