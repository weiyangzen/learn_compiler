# Research: sources/llvm-project/clang/test/CodeGen/X86/x86-64-inline-asm.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86-64-inline-asm.c`
Purpose: Exercise x86_64 inline asm parsing, diagnostics, and numeric-constant emission in backend-visible assembly/IR. Important symbols/config: `f` checks warning/error for scale factor without index; `g` tests `"m"` memory operand with XMM move; `pr40890` tests `"n"` constant constraint on field offsets, large immediates, and `movabsq`. Dependencies/integration: uses `-verify` diagnostics and `FileCheck` against emitted assembly. Risks/study notes: tightly coupled to exact asm pretty-printing and constant formatting; useful for studying how Clang preserves constant expressions in inline asm operands.
