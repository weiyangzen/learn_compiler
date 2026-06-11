# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF_riscv.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF_riscv.h`
- Purpose: ELF/RISC-V target entry points plus relaxation-pass factory. Important symbols are `createLinkGraphFromELFObject_riscv`, `link_ELF_riscv`, and `createRelaxationPass_ELF_riscv`.
- Dependencies / integration: similar role to LoongArch, with explicit relaxation support as part of the linker pipeline. Risks and study notes: correctness depends on pass placement after allocation.
