# Research: sources/llvm-project/clang/test/CodeGen/X86/rdrand-builtins.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/rdrand-builtins.c`
Purpose: checks RDRAND/RDSEED intrinsics lower correctly, including the special synthesized 64-bit-on-i386 wrapper path. Important symbols are `_rdrand{16,32,64}_step` and `_rdseed{16,32,64}_step`; on x86_64 they map directly to `llvm.x86.rdrand/rdseed.*`, while i386 `_rdrand64_step` is expanded into two 32-bit draws, status checks, combined result storage, and zeroing on failure. Integration role: this file tests both raw builtin lowering and header wrapper logic for unsupported native widths. Risk/study note: the i386 64-bit path is the most ABI-sensitive part because it implements library-visible behavior in C wrapper code.
