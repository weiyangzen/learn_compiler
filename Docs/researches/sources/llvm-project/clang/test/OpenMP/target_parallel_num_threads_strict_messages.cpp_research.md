# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_num_threads_strict_messages.cpp

Source group: `group-005940-43c13c4ee84b`
Grouped report: `Docs/researches/groups/group-005940-43c13c4ee84b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_num_threads_strict_messages.cpp`
- Purpose: diagnostic test for GPUs where `strict` on `num_threads` is parsed but warned as unsupported and ignored on target device compilation.
- Important symbols/configuration: `F1`/`F2`/`F3` macros isolate member-function, `target parallel`, and template cases; `TARGET` gates device-only expected warnings.
- Dependencies/integration: RUN lines build host bitcode first, then compile AMDGCN and SPIR-V target-device IR using `-fopenmp-host-ir-file-path`, so the test covers both target backends through the same source patterns.
- Risks/study notes: warning text is the contract here, so wording changes will break the test; this file is a good map of where semantic support diverges between generic OpenMP parsing and GPU backend/runtime capability.
