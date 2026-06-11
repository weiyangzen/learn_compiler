# Research: sources/llvm-project/clang/include/clang/ExtractAPI/APIRecords.inc

Source group: `group-004801-f2a51d5cbbeb`
Grouped report: `Docs/researches/groups/group-004801-f2a51d5cbbeb_research.md`

## `sources/llvm-project/clang/include/clang/ExtractAPI/APIRecords.inc`
Purpose: X-macro inventory of the `APIRecord` class hierarchy and the subset of record kinds that are also `RecordContext`s.

Important symbols/configuration:
- `CONCRETE_RECORD` and `ABSTRACT_RECORD` enumerate inheritance relationships and kind tags.
- `RECORD_CONTEXT` separately enumerates types that can contain child records.
- Included by other headers to generate visitor/casting boilerplate.

Dependencies:
- Coupled tightly to `API.h` record declarations and `RecordKind` enum values.

Integration role:
- Drives code generation patterns in `Serialization/APISetVisitor.h` and likely implementation files.
- Reduces duplication when adding new record kinds, but requires synchronized updates in multiple places.

Risks:
- Drift between this file and `API.h` is a structural failure mode.
- Macro-driven metaprogramming obscures compile errors when hierarchy changes are incomplete.

Study notes:
- Treat this as the authoritative registry for traversal/casting participation, not for payload definitions.
