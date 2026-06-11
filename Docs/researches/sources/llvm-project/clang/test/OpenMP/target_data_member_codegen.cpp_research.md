# Research: sources/llvm-project/clang/test/OpenMP/target_data_member_codegen.cpp

Source group: `group-005919-19638bf3c3c5`
Grouped report: `Docs/researches/groups/group-005919-19638bf3c3c5_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_data_member_codegen.cpp`
- Purpose: checks simple member-pointer mapping in a `target` region.
- Important symbols/config:
  - Struct `S { double *p; }`.
  - `main` uses `#pragma omp target map(s.p)`.
  - FileCheck expects:
    - sizes `[ptr-size, 0]`,
    - map types `[3, 288]`,
    - kernel launch with stored map arrays.
- Dependencies: target-region lowering, implicit mapping of pointer member plus attach/member metadata.
- Integration role: minimal regression for member access mapping in `target` rather than `target data`.
- Risks: tiny test with little surrounding context; exact constant `288` matters.
- Study notes: useful baseline before reading larger member-mapping tests.
