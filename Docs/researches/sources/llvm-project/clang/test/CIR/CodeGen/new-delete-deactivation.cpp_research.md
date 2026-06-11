# Research: sources/llvm-project/clang/test/CIR/CodeGen/new-delete-deactivation.cpp

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/new-delete-deactivation.cpp`
- Purpose: checks deactivation of cleanup delete paths after successful placement of a newly constructed object.
- Important symbols/configuration: `A`, `B`, `makeB`, and tests `deact_simple`, `deact_if`, `deact_ternary`, `deact_while_cond`, `deact_switch`; CIR allocates `cleanup.isactive` flags around `new`/constructor regions.
- Dependencies/integration: integrates object construction, EH cleanup, control-flow constructs, and conditional delete emission for replaceable global `new`/`delete`.
- Risks/study notes: the active-flag protocol is the central invariant; if the flag is cleared too early or too late, exceptions will leak or double-delete.
