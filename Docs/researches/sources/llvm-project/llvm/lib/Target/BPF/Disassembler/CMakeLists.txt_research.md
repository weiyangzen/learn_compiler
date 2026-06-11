# Research: sources/llvm-project/llvm/lib/Target/BPF/Disassembler/CMakeLists.txt

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/Disassembler/CMakeLists.txt`
Purpose: builds the standalone BPF disassembler library. Important configuration: one-source `LLVMBPFDisassembler` component linked against `MCDisassembler`, `MC`, `BPFInfo`, and `Support`. Integration role: keeps disassembly separate from codegen/MC-desc pieces.
