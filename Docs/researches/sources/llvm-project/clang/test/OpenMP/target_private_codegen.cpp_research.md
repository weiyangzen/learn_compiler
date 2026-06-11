# Research: sources/llvm-project/clang/test/OpenMP/target_private_codegen.cpp

Source group: `group-005940-43c13c4ee84b`
Grouped report: `Docs/researches/groups/group-005940-43c13c4ee84b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_private_codegen.cpp`
- Purpose: target-device codegen test for `private(...)` on `target`, including scalars, fixed arrays, VLAs, structs, member functions, templates, and 32/64-bit targets.
- Important symbols/configuration: `foo`, `ftemplate`, `fstatic`, `S1::r1`, and `bar` drive cases; checks focus on local allocas for private copies, VLA stack save/restore, and use of those private instances inside the outlined target regions.
- Dependencies/integration: target-side only, with host bitcode supplied via `-fopenmp-host-ir-file-path`; `-fopenmp-simd` runs ensure no OpenMP runtime/offload calls are emitted.
- Risks/study notes: line-by-line IR matching is vulnerable to layout changes, especially around VLA lowering; the key study point is that `private` on `target` becomes region-local storage without host initialization, even for member code and multidimensional VLAs.
