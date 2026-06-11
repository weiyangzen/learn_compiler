# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/ms-x86-intrinsics.c

Source group: `group-005067-69c6cf79f07d`
Grouped report: `Docs/researches/groups/group-005067-69c6cf79f07d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/ms-x86-intrinsics.c`
- Purpose: validates MS-style x86 intrinsics and pragmas under `-fms-extensions`, covering 128-bit funnel shifts and `cpuid`/`cpuidex`.
- Key symbols/config: declares `__shiftleft128` and `__shiftright128`, then expects lowering to `llvm.fshl.i64` / `llvm.fshr.i64` after zero-extending the `unsigned char` shift amount. `#pragma intrinsic(__cpuid)` and `#pragma intrinsic(__cpuidex)` are exercised via `cir.cpuid` and LLVM inline asm with `"cpuid"`.
- Integration/risk/study notes: this file bridges language-mode features and codegen, not just builtin headers. The `cpuid` tests are important because they validate output tuple extraction and writes into either pointer or local array storage, and they implicitly depend on exact operand ordering for the inline-asm ABI.
