# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/kernels.c

Source group: `group-005082-4ddadef971d8`
Grouped report: `Docs/researches/groups/group-005082-4ddadef971d8_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/kernels.c`
- Purpose: broad coverage file for `#pragma acc kernels`, spanning region formation, control clauses, device-type specialization, wait/async forms, and attached data clauses.
- Important symbols/configuration: first function checks `acc.kernels` with `default`, `self`, `if`, `num_workers`, `vector_length`, `async`, `num_gangs`, and `wait`; second function checks data operands via `acc.deviceptr`, `acc.nocreate`, `acc.present`, and `acc.attach`, plus trailing cleanup ops like `acc.delete`/`acc.detach`.
- Dependencies/integration: integrates CIR statement lowering inside kernels regions, including a real `while(1)` body, and exercises ACC clause grouping rules where one clause value fans out across multiple `device_type` entries.
- Risks/study notes: this is a syntax-matrix regression test, so exact operand packing and attribute grouping matter a lot; especially sensitive are device-type-scoped clause replication, async/wait propagation, and LIFO cleanup ordering after data-clause kernels regions.
