# Research: sources/llvm-project/clang/test/CodeGen/annotations-global.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/annotations-global.c`
Purpose: broad test for annotation metadata on globals, static locals, functions, and address-space-qualified globals, including r600/AS1 global-annotation layout. Important symbols/config: `sfoo`, `foo`, function `a`, static local `bar`, `addrspace1_var`, eleven expected annotation entries, and `addrspacecast` for AS1 globals; integration is `@llvm.global.annotations` construction across storage classes and target address spaces. Risks/study notes: both annotation ordering and the pointee address space of the annotations table are observable on some targets.
