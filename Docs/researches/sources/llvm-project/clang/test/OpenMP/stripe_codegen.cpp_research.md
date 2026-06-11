# Research: sources/llvm-project/clang/test/OpenMP/stripe_codegen.cpp

Source group: `group-005917-82085aeab671`
Grouped report: `Docs/researches/groups/group-005917-82085aeab671_research.md`

## `sources/llvm-project/clang/test/OpenMP/stripe_codegen.cpp`
Purpose: exhaustive LLVM IR regression suite for `#pragma omp stripe`, including constructors, plain loops, nested loops, `omp for`, `collapse`, `parallel for`, templates, variable stripe sizes, and range-for loops. Important symbols/config: `body(...)`, global `S s`, functions `foo1`-`foo10`, template `foo7`, `data_t`, dual `CHECK1`/`CHECK2` for direct compile and PCH inclusion, many checks on synthetic IVs like `.dotfloor_*`/`.dotstripe_*`, OpenMP runtime calls `__kmpc_*`, and loop metadata `llvm.loop.mustprogress`. Dependencies: OpenMP loop canonicalization, outlining, static scheduling runtime ABI, range-for lowering, template instantiation, PCH serialization. Integration role: this is the main lowering contract for stripe, showing it becomes tiled/striped nested control flow and composes with other OpenMP constructs. Risks/study notes: variable stripe size `foo8` explicitly clamps non-positive values to `1` in generated control flow, and collapsed forms (`foo4`, `foo5`) are the highest-risk areas because they combine stripe with flattened iteration spaces.
