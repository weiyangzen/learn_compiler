# Research: sources/llvm-project/clang/test/CIR/CodeGen/amdgpu-stack-alloca-array-decay.cpp

Source group: `group-005052-e6f12259ac37`
Grouped report: `Docs/researches/groups/group-005052-e6f12259ac37_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/amdgpu-stack-alloca-array-decay.cpp`
- Purpose: tests decay of a stack-allocated array in AMDGPU private memory to a generic `const char *`.
- Key symbols: `foo()`, local `fmt[] = "hello"`, `tmp`.
- Configuration: compares CIR, CIR-to-LLVM, and classic LLVM for AS5 allocas and subsequent `addrspacecast`.
- Integration role: ensures CIR handles a common local-array decay case by casting the alloca storage from private AS to flat before applying `array_to_ptrdecay`.
- Risks/study notes: this is a narrow but important case because the temporary pointer variable itself also lives in AS5; both source and destination stack slots need casting before normal C semantics resume.
