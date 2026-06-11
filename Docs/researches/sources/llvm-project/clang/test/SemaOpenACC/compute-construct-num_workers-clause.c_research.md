# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-num_workers-clause.c

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-num_workers-clause.c`
Purpose: C semantic checks for `num_workers`, covering duplicates, device-type scoping, integer typing, and directive applicability. `Test` and `no_dupes_since_last_device_type` validate `parallel`/`kernels` legality, `serial`/`loop` rejection, enum acceptance, incomplete-type rejection, and per-device-type conflict tracking. Integration role: parallels `num_gangs` but with single-argument semantics. Risk: clause-region conflict diagnostics depend on normalized device-type names, as seen in the `radEon` case.
