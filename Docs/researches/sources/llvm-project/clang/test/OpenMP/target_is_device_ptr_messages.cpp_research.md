# Research: sources/llvm-project/clang/test/OpenMP/target_is_device_ptr_messages.cpp

Source group: `group-005925-30f09505bf88`
Grouped report: `Docs/researches/groups/group-005925-30f09505bf88_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_is_device_ptr_messages.cpp`
- **Purpose:** Negative semantic test for `#pragma omp target is_device_ptr(...)` parsing and clause validation across OpenMP 4.5/5.0, plus `-fopenmp-simd` no-runtime parsing mode.
- **Important symbols/configuration:** `SA::func`, template `tmain<T, I>`, and `main` exercise scalars, references, arrays, pointer refs, structs, and mapping/private/firstprivate conflicts. `// expected-error`, `expected-note`, and `expected-error2` annotations define the diagnostic contract.
- **Dependencies/integration role:** Runs through `%clang_cc1 -verify`; depends on Clang’s OpenMP parser/semantic analysis, not runtime codegen. The duplicated cases in member, template, and non-template contexts ensure instantiation-path diagnostics match direct analysis.
- **Risks/study notes:** This file is sensitive to exact wording and emission count of diagnostics. The interesting edge cases are: arrays are accepted, plain scalars/references are rejected, `map` conflicts with `is_device_ptr`, and `private`/`firstprivate` on the same symbol are explicitly diagnosed.
