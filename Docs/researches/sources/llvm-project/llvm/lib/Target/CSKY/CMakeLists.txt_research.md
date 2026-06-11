# Research: sources/llvm-project/llvm/lib/Target/CSKY/CMakeLists.txt

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CMakeLists.txt`
Purpose: builds the CSKY target and generates its tables. Important configuration: numerous `tablegen(...)` outputs for matcher/writer/compress/disassembler/emitter/pseudo-lowering/register/subtarget data, plus `add_llvm_target(CSKYCodeGen ...)` and MC subdirectories. Integration role: equivalent to the BPF target build map, showing CSKY’s split across codegen/asmparser/disassembler/MC/targetinfo.
