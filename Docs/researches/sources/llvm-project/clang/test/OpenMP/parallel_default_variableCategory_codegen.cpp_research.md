# Research: sources/llvm-project/clang/test/OpenMP/parallel_default_variableCategory_codegen.cpp

Source group: `group-005894-1ab10b6c8690`
Grouped report: `Docs/researches/groups/group-005894-1ab10b6c8690_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_default_variableCategory_codegen.cpp`
Purpose: Codegen test for OpenMP 6.0 variable-category modifiers in `default(shared:...)` on `task` constructs nested inside `parallel masked`.

Important symbols/configuration:
- `RUN`: `%clang_cc1 -fopenmp -fopenmp-version=60 -emit-llvm`.
- Cases cover `default(shared:scalar)`, `default(shared:pointer)`, `default(shared:aggregate)`, and `default(shared:all)`.
- Local state is shaped to expose category handling:
  - scalar `x`
  - pointer `xPtr`
  - aggregate `aggregate[VECTOR_SIZE]`

Dependencies/integration role:
- Confirms Clang classifies captured variables correctly when building task data environments.
- Uses `__kmpc_omp_task_alloc` checks rather than full IR matching, so the test focuses on capture layout and which values are stored into task frames.

Risks:
- Category-based capture lowering is subtle; small frontend representation changes can reorder stores and break checks.
- The test is narrow: it validates a few representative categories, not the full modifier matrix.

Study notes:
- The two `shared:aggregate` tasks differ only by explicit `shared(x)`, which helps isolate implicit category behavior.
- `parallel masked` is just the enclosing execution context; the real subject is task capture lowering under OpenMP 6.0 defaults.
