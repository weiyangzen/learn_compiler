# Research: sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/PPC.cpp

Source group: `group-004894-4e11d74efa31`
Grouped report: `Docs/researches/groups/group-004894-4e11d74efa31_research.md`

## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/PPC.cpp`
- Purpose: handles extensive PowerPC-specific builtin lowering for CPU detection, AltiVec/VSX vector ops, MMA/crypto helpers, atomics, inline-asm reservation loads, floating-point helpers, and miscellaneous ISA utilities.
- Important symbols: `emitPPCLoadReserveIntrinsic` emits `ldarx/lwarx/lharx/lbarx` via inline asm; `EmitPPCBuiltinCpu` implements `__builtin_cpu_is` / `__builtin_cpu_supports` using `PPCTargetParser.def`; `EmitPPCBuiltinExpr` contains the main lowering switch and explicitly preserves argument evaluation order.
- Dependencies: `CGBuiltin.h`, `llvm/IR/IntrinsicsPowerPC.h`, `llvm/TargetParser/PPCTargetParser.def`, `clang/Basic/BuiltinsPPC.def`, target endianness queries, constrained-FP mode, and generic atomic helpers.
- Integration role: this is a major compatibility layer between Clang builtin APIs and PowerPC backend expectations. It handles endian-aware lane/index rewriting, pointer-based result storage for MMA/VSX pair/accumulator builtins, custom immediate insertion for AES/Galois/hash builtins, and OS-specific CPU-feature probing.
- Risks: many paths depend on constant integer operands and sometimes only `assert` them; endian handling is pervasive and easy to regress; several builtins intentionally lower to loads/stores around an intrinsic rather than a direct call, which is sensitive to pointer types and alignment; inline asm load-reserve lowering depends on target clobber strings.
- Study notes: the file mixes three styles of lowering: direct intrinsic calls, standard LLVM IR synthesis for more optimizable behavior, and custom pointer/result marshaling for MMA-style builtins. The macro-expanded PPC builtin blocks are central to understanding coverage.
