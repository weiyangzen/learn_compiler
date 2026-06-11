# Research: sources/llvm-project/clang/test/OpenMP/taskloop_simd_private_codegen.cpp

Source group: `group-005983-9e87d6e8e9e6`
Grouped report: `Docs/researches/groups/group-005983-9e87d6e8e9e6_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_private_codegen.cpp`
- Purpose: Codegen regression test for `private(...)` on `taskloop simd`, with templates, lambdas, blocks, arrays, and simd-only suppression.
- Important setup: templated `S<T>` plus stack arrays and class objects force construction/destruction of private task copies; the default path also includes a regular `#pragma omp task` after the taskloop to ensure runtime lowering remains active in the TU.
- Key symbols/checks: verifies no original-variable capture struct is needed for `private`, task allocation sizes, private storage layouts, synthesized mapping helper for private addresses, duplicate-init callbacks for task duplication, and destructor callbacks for class privates.
- Dependencies: Clang OpenMP codegen, task ABI, LLVM IR/FileCheck, plus lambda/block lowering in conditional sections.
- Integration role: Contrasts with `lastprivate_codegen`: private items get per-task storage and mapping but no final copy-out to originals.
- Risks/study notes: The `CHECK-NOT` on capture storage is important: regressions can accidentally capture original addresses for pure-private data. This file is the clearest ABI reference for taskloop-simd private storage creation.
