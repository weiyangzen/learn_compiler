# Research: sources/llvm-project/clang/test/CodeGen/RISCV/attr-hw-shadow-stack.c

Source group: `group-005177-d6252bc780cd`
Grouped report: `Docs/researches/groups/group-005177-d6252bc780cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/attr-hw-shadow-stack.c`
Purpose: minimal attribute test for RISC-V hardware shadow stack emission under `-fcf-protection=return`. It compiles both `riscv64` and `riscv32` with `+zimop`, checking that emitted LLVM function attributes include `"hw-shadow-stack"` only when the protection flag is enabled. Important symbols are just `foo` and the `CHECK`/`NOSHADOWSTACK` assertions against function attributes. Integration role: this is a frontend option-to-IR-attribute contract test, not an instruction-selection test. Risks/study notes: the test is intentionally tiny, so any change in attribute spelling or gating logic will fail loudly; it does not validate downstream codegen use of the attribute.
