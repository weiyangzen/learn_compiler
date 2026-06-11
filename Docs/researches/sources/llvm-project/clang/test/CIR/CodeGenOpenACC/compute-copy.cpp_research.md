# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-copy.cpp

Source group: `group-005075-d5c2d4e5510d`
Grouped report: `Docs/researches/groups/group-005075-d5c2d4e5510d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-copy.cpp`
- Purpose: C++-specific regression test for `copy` lowering on implicit `this`, unqualified member references, explicit `this->` member references, nested struct members, and both inline and out-of-line member functions.
- Important configuration: same CIR OpenACC pipeline as the C tests, checked with `FileCheck`.
- Important symbols: `InnerStructTy`, `StructTy`, inline member `InlineFunc`, out-of-line member `OutlineFunc`, and `InlineUse`. The test checks `this` materialization through `cir.alloca`/`cir.store`/`cir.load`, then member lookup with `cir.get_member`.
- Dependencies and integration role: exercises C++ semantic analysis for member expressions inside OpenACC clauses and verifies CIR name rendering such as `"this->scalarMember"` and `"this->iSTy.Member"`. It complements the C file by proving the same ACC ops are emitted after C++ member-expression lowering.
- Coverage highlights: scalar member copy, array element copy, 2D array element copy, copying a nested struct as a whole, and copying nested array members through both implicit and explicit `this`.
- Risks: this test hard-codes member field indices in `cir.get_member` and stringified clause names, so record-layout or naming-format changes will require updates.
- Study notes: the interesting detail is that OpenACC clause names preserve C++ source spelling after semantic normalization, while the actual pointer base is always the loaded `this` pointer.
