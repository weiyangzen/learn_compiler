# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vmulhsu-eew64-overloaded.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vmulhsu-eew64-overloaded.c`
Purpose: positive IRGen test for overloaded signed-times-unsigned high-half multiply on 64-bit elements. Important symbols/config: generic `__riscv_vmulhsu` accepts signed vector plus unsigned vector/scalar, requires `+v`, and checks masked/unmasked lowering to `llvm.riscv.vmulhsu*`. Dependencies/integration: validates mixed signedness overload selection and the `+v`-only availability of EEW=64 forms. Risks/study notes: signed/unsigned operand typing is the main subtlety; the file is otherwise the same matrix pattern as `vmulh`.
