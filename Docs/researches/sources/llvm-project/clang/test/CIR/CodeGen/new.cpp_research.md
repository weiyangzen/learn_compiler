# Research: sources/llvm-project/clang/test/CIR/CodeGen/new.cpp

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/new.cpp`
Purpose: exhaustive CIR codegen coverage for C++ `new`/`new[]`, comparing CIR, CIR→LLVM, and OGCG on scalar/object allocation, array cookies, zero/value/init-list initialization, constructor loops, multidimensional arrays, and overflow-aware dynamic sizing.  
Important symbols/configuration: `%clang_cc1 -std=c++20 -fclangir`, `-emit-cir`, `-emit-llvm`, `--mlir-print-ir-before=cir-lowering-prepare`; key runtime entrypoints are `_Znwm` and `_Znam`; key CIR ops are `cir.call`, `cir.cast`, `cir.ptr_stride`, `cir.mul.overflow`, `cir.add.overflow`, `cir.libc.memset`, and lowered `cir.array.ctor` loops.  
Dependencies/integration role: validates the CIR lowering contract against LLVM and legacy Clang codegen for ABI-relevant behaviors like array cookies, alignment offsets, constructor invocation order, memset-based zero fill, and overflow saturation to `-1`.  
Risks/study notes: this file is a hotspot for regressions because it mixes trivial/non-trivial element types, aligned types, partial initialization, GNU/C complex, value-init semantics, and pre/post-lowering expectations; especially important are cookie layout (`C`, `D`, `E`), per-element ctor lowering from `cir.array.ctor`, and the deliberate CIR/OGCG divergence for `OuterZero` zero-init strategy.
