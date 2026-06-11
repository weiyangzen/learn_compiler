# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/parallel.c

Source group: `group-005086-0db7f6c86603`
Grouped report: `Docs/researches/groups/group-005086-0db7f6c86603_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/parallel.c`
- Purpose: coverage test for CIR lowering of `#pragma acc parallel`, both control/execution clauses and data clauses.
- Key symbols: `acc_parallel(int cond)` drives clause tests that depend on runtime expressions; `acc_parallel_data_clauses(int *arg1, int *arg2)` covers data operands and cleanup generation.
- Clause/configuration coverage: `default(none|present)`, `self`, `if`, `num_workers`, `vector_length`, `async`, `num_gangs`, and `wait`, with repeated clauses, `device_type(...)` overrides, queue/devnum forms, and expression lowering from `cond`.
- What is verified: `acc.parallel` op emission, correct operand conversions (`int` to `i1`, `si32`, `ui32`), clause aggregation across default and device-specific entries, and lowering of structured bodies like `while(1){}` inside the parallel region.
- Data-clause coverage: `deviceptr`, `no_create`, `present`, and `attach` are lowered into explicit ACC data ops before the region and matching cleanup ops after it (`acc.delete` or `acc.detach`), including async/device-type propagation and reverse-order teardown for multi-operand clauses.
- Integration role: this file checks that OpenACC parallel-region semantics become explicit CIR/ACC region operands and cleanup operations, not just attributes, which is important for later data-lifetime and runtime-lowering stages.
- Dependencies visible here: `acc.parallel`, `acc.deviceptr`, `acc.nocreate`, `acc.present`, `acc.attach`, `acc.delete`, `acc.detach`, CIR `while`/casts/constants, and `FileCheck`.
- Risks: especially brittle to clause-printing order, signedness/type choices in conversions, and cleanup sequencing for data clauses. The test also hardcodes that `present`/`no_create` use `acc.delete`, while `attach` uses `acc.detach`.
- Study notes: separate the file mentally into region-control clauses first and data mapping clauses second; the second half is effectively a lifetime-management test for parallel-region data operands.
