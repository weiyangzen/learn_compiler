# Research: sources/llvm-project/clang/test/PCH/field-designator.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/field-designator.c`
Purpose: regression that field designators naming members of anonymous structs/unions imported from PCH do not spuriously fail. Important symbols are `struct U` with nested anonymous union/struct and `static const struct U plan = { .e = 1 };`. Dependencies/integration: anonymous aggregate member lookup in designated initializers. Risk/study note: user-facing false-positive diagnostic prevention.
