# Research: sources/libabigail/src/abg-reporter-priv.h

Source group: `group-004739-8b860bf1afb3`
Grouped report: `Docs/researches/groups/group-004739-8b860bf1afb3_research.md`

## `sources/libabigail/src/abg-reporter-priv.h`

- Purpose: private interface for reporter internals; declares shared reporting helpers and macros reused by `*::report()` implementations.
- Important symbols: three early-return macros for canonical diff deduplication (`RETURN_IF_BEING_REPORTED_OR_WAS_REPORTED_EARLIER*`), the `diff_kind` enum for section headers, and declarations for all private formatting/reporting helpers implemented in `abg-reporter-priv.cc`.
- Dependencies/configuration: includes public comparison/reporter headers (`abg-comparison.h`, `abg-reporter.h`), so this header bridges public diff types with private reporting logic.
- Integration role: centralizes private reporter APIs so diff classes can call consistent helpers for location text, size/alignment text, member headers, changed function/variable summaries, symbol diffs, and impacted-interface reporting.
- Risks: the macros assume local names like `d`, `out`, and `indent` exist in the caller scope, so they are convenient but tightly coupled and brittle under refactoring. They also hide control flow with `return`, which makes report functions harder to reason about.
- Study notes: reading this header first is useful because it gives the reporting surface area and the intended reuse pattern before diving into the large implementation file.
