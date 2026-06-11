# Research: sources/llvm-project/clang/test/CodeGen/cfi-unchecked-callee-attribute.cpp

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cfi-unchecked-callee-attribute.cpp`
- Purpose: tests propagation of `cfi_unchecked_callee` through globals, constexprs, casts, arrays, function arguments, and member-function pointers.
- Important symbols/configuration: unchecked free function `unchecked`, struct `A` with unchecked methods, and globals initialized from unchecked references.
- Dependencies/integration: checks that stored references use `no_cfi` wrappers, checked call paths still test loaded function pointers, and unchecked call paths invoke directly without `llvm.type.test`.
- Risks/study notes: explicit casts only silence warnings; they do not restore checked jump-table references. This file is mostly about representation of unchecked symbols in IR.
