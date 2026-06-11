# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/loop.cpp

Source group: `group-005086-0db7f6c86603`
Grouped report: `Docs/researches/groups/group-005086-0db7f6c86603_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/loop.cpp`
- Purpose: broad coverage test for lowering `#pragma acc loop` into CIR/ACC IR across plain loops, nested loops, and loops nested inside `kernels`, `parallel`, and `serial` regions.
- Key symbol: `extern "C" void acc_loop(int *A, int *B, int *C, int N)` is the single driver; the first loop also checks normal loop-body CIR generation (`A[I] = B[I] + C[I]`) inside an `acc.loop`.
- Clause/configuration coverage: `seq`, `independent`, `auto`, `collapse`, `tile`, `worker`, `vector`, and `gang`, including repeated clauses, `device_type(...)` specialization, numeric arguments derived from `N`, wildcard tile/static forms using `-1`, and mixed device-specific/default entries.
- What is verified: emitted `acc.loop` forms, attribute sets and ordering, constant materialization, `builtin.unrealized_conversion_cast` for OpenACC integer operands, and nested `cir.for`/`cir.scope` structure. Later blocks specifically check automatic default parallelism clauses added by context: plain `loop` becomes `independent`, inside `kernels` becomes `auto_`, inside `serial` becomes `seq`.
- Integration role: this is the main syntax-to-IR conformance test for OpenACC loop clause lowering in CIR, exercising how clause parsing, device-type partitioning, and region context affect the final `acc.loop` op.
- Dependencies visible here: OpenACC pragmas, CIR loop/control-flow ops, ACC region ops (`acc.parallel`, `acc.kernels`, `acc.serial`, `acc.loop`), and MLIR arith constants for tile/gang metadata.
- Risks: checks are sensitive to attribute merge rules, device-type list ordering, default-clause insertion, and exact cast/value types (`si32`, `ui32`, `i64`). Any refactor in clause canonicalization or printing can invalidate many assertions at once.
- Study notes: the file is easiest to read in blocks: basic loop shape, scalar loop attributes, nested-loop structural clauses (`collapse`/`tile`), then execution-mapping clauses (`worker`/`vector`/`gang`) under different enclosing constructs.
