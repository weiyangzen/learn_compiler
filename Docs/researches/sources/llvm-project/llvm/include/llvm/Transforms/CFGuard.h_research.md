# Research: sources/llvm-project/llvm/include/llvm/Transforms/CFGuard.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/CFGuard.h`
Purpose: API surface for Windows Control Flow Guard instrumentation and detection helpers. Important symbols: `CFGuardPass`, legacy `createCFGuardPass`, `isCFGuardCall`, `isCFGuardFunction`, and nested `Mechanism` enum. Dependencies: pass manager, `Compiler.h`, forward declarations for IR nodes. Integration role: transform pass plus classification helpers used in Windows codegen/linking flows. Risks/study notes: `Mechanism` is declared but not wired into the public constructor here, so mechanism selection may be internal or legacy-only.
