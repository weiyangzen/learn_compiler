# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-vector_length-clause.c

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-vector_length-clause.c`
Purpose: C semantic tests for `vector_length`, mirroring `num_workers` with duplicates, device-type region conflicts, integer-type checking, and directive legality. `Test` and `no_dupes_since_last_device_type` verify `parallel`/`kernels` support, `serial`/`loop` rejection, enum acceptance, incomplete-type errors, and cross-device conflict notes. Integration role: locks single-expression tuning-clause behavior. Risk: shared helper changes may affect this and `num_workers` simultaneously.
