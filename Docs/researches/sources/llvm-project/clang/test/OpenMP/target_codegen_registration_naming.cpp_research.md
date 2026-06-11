# Research: sources/llvm-project/clang/test/OpenMP/target_codegen_registration_naming.cpp

Source group: `group-005919-19638bf3c3c5`
Grouped report: `Docs/researches/groups/group-005919-19638bf3c3c5_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_codegen_registration_naming.cpp`
- Purpose: validates offloading entry naming when target regions appear in a normal function and inside a lambda nested under `parallel`.
- Important symbols/config:
  - `nested(int)` contains:
    - one direct `target` region,
    - a lambda `F` with `parallel` and inner `target`.
  - FileCheck captures function name `[[NNAME]]`, lambda body `[[LNAME]]`, parallel outlined function `[[PNAME]]`, and two offload entries sharing the enclosing function name but different line numbers.
  - Metadata checks require exactly two `!omp_offload.info` entries keyed by function name plus line numbers.
- Dependencies: C++11 lambdas, OpenMP parallel outlining, target region naming, PCH serialization.
- Integration role: proves that nested outlining does not lose the original source-function identity in offload entry naming/metadata.
- Risks: sensitive to mangling changes, lambda naming changes, or different line-number attribution.
- Study notes: useful companion to the previous file if investigating how Clang forms `__omp_offloading_<fileid>_<func>_l<line>` names.
