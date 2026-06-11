# Research: sources/llvm-project/clang/test/CodeGen/X86/fma-builtins-constrained.c

Source group: `group-005733-7a1efc6e7e6b`
Grouped report: `Docs/researches/groups/group-005733-7a1efc6e7e6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/fma-builtins-constrained.c`
Checks FMA builtin lowering in optimized code for both unconstrained and strict-exception modes, with `STRICT` enabling `#pragma float_control(except, on)` to ensure AST-level exception metadata wins over command-line defaults. The file covers 128-bit and 256-bit forms of `fmadd/fmsub/fnmadd/fnmsub` plus `fmaddsub/fmsubadd`, and matches both LLVM IR (`llvm.fma.*`, `llvm.experimental.constrained.fma.*`, `llvm.x86.fma.vfmaddsub.*`) and final assembly mnemonics.

Its integration role is verifying the whole stack from intrinsic headers to IR selection to backend instruction choice under `+fma` and `-O2`. Risks are optimization sensitivity and lack of semantic value checks; study note: scalar `ss/sd` forms are especially useful because they show lane extraction/reinsertion behavior.
