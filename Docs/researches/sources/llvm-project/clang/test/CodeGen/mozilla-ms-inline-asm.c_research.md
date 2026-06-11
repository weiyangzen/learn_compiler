# Research: sources/llvm-project/clang/test/CodeGen/mozilla-ms-inline-asm.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/mozilla-ms-inline-asm.c`
Purpose: Mozilla-derived regression for large MS inline asm blocks lowered as one LLVM asm blob. `invoke` uses stack adjustment, a local label, helper call `invoke_copy_to_stack`, and an indirect vtable-style call; checks focus on operand capture and clobbers. Integration role is `-fasm-blocks` parsing/lowering; risks are label uniquing, ESP/EBP handling, and memory operand binding.
