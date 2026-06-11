# Research: sources/llvm-project/clang/test/CodeGen/X86/x86-cf-protection.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86-cf-protection.c`
Purpose: Verify `-fcf-protection` affects predefined macros, target validation, and emitted module metadata. Important symbols/config: preprocess checks for `__CET__` values `1/2/3`, negative check for unsupported CPU, IR metadata checks `cf-protection-return/branch`. Dependencies/integration: trivial `foo` exists only to force IR emission; spans preprocessor and CodeGen layers. Risks/study notes: no per-function behavior tested, only TU-level feature plumbing.
