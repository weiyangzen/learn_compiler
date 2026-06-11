# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/OrcABISupport.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/OrcABISupport.h`
- Purpose: target-ABI support library for ORC trampolines, resolvers, and indirect stubs across many architectures.
- Important symbols: `getIndirectStubsBlockSizes`, `OrcGenericABI`, and concrete ABI classes `OrcAArch64`, `OrcX86_64_{Base,SysV,Win32}`, `OrcI386`, `OrcMips32_{Base,Le,Be}`, `OrcMips64`, `OrcRiscv64`, `OrcLoongArch64`.
- Dependencies / integration: consumed by both local and EPC indirection utilities. Constants like `PointerSize`, `TrampolineSize`, `StubSize`, `ResolverCodeSize`, and emission routines are binary-interface-defining.
- Risks / study notes: this is extremely ABI-sensitive handwritten machine-code support. `OrcGenericABI` explicitly does not support lazy JITing and uses `llvm_unreachable`, so callers must select a real architecture class when lazy features are needed.
