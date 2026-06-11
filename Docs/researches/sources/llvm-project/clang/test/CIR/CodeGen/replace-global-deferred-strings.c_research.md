# Research: sources/llvm-project/clang/test/CIR/CodeGen/replace-global-deferred-strings.c

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/replace-global-deferred-strings.c`
Purpose: regression test for `CIRGenModule::replaceGlobal` when deferred string globals are replaced and internal tracking must stay valid. Important symbols are `g_state`, `names`, the string globals for `"n1"`/`"n2"`, and the comment about `lastGlobalOp` dangling. Integration role: this specifically exercises global replacement during CIR generation, not language semantics. Risks/study notes: ordering matters; if replacement invalidates the tracked last global, later emitted globals can corrupt or crash emission.
