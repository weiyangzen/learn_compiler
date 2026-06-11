# Research: sources/llvm-project/llvm/lib/Target/BPF/TargetInfo/BPFTargetInfo.cpp

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/TargetInfo/BPFTargetInfo.cpp`
Purpose: declares the three BPF `Target` singletons and registers them with LLVM. Important symbols: `getTheBPFleTarget`, `getTheBPFbeTarget`, `getTheBPFTarget`, and `LLVMInitializeBPFTargetInfo`. Integration role: creates the entry points other MC/codegen layers register against. Study note: the generic `bpf` target is registered as “host endian,” while `bpfel`/`bpfeb` are explicit and JIT-enabled.
