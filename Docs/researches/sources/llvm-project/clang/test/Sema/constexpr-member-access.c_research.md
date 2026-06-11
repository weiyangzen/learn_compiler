# Research: sources/llvm-project/clang/test/Sema/constexpr-member-access.c

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/constexpr-member-access.c`
Purpose: C23 constexpr regression for member access on constexpr structs/unions and compound literals. It checks which member reads remain integral constant expressions.
Important symbols/config: macro `comptime_if`, `enum E`, union `U`, structs `S1`/`S2`, constexpr globals `V1`..`V4`, and `gh178349()`. Integration role: covers newly added C23 constexpr object/member semantics in Sema. Risks/study notes: pointer indirection through `P1->b` is intentionally rejected even though direct `V1.b` is fine.
