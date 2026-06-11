# Research: sources/llvm-project/clang/test/CIR/CodeGen/predefined-expr.c

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/predefined-expr.c`
Purpose: verifies emission of predefined-function-name globals and string literals for `__func__`, `__FUNCTION__`, and `__PRETTY_FUNCTION__`. Important symbols are the generated globals (`@__func__.*`, `@__PRETTY_FUNCTION__.*`, `@staticFuncName.name`, string globals), and the note that CIR still lacks `unnamed_addr` parity with OGCG. Integration role: this checks global constant materialization and linkage/visibility details rather than runtime behavior. Risks/study notes: differences are mostly in global attributes/naming; the `TODO(cir)` comments mark known gaps rather than failures.
