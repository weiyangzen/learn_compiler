# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined.cpp

Source group: `group-005074-23c9df78dd90`
Grouped report: `Docs/researches/groups/group-005074-23c9df78dd90_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined.cpp`

- Purpose: broad lowering test for OpenACC combined constructs in CIR, covering `parallel loop`, `serial loop`, and `kernels loop` plus a large matrix of clause combinations.
- Important symbols/configuration: two exported test entry points, `acc_combined(int N, int cond)` and `acc_combined_data_clauses(int *arg1, int *arg2)`. The file checks emission of `acc.parallel`, `acc.serial`, `acc.kernels`, nested `acc.loop combined(...)`, and clause attributes for `default`, `seq`, `auto`, `independent`, `collapse`, `tile`, `gang`, `worker`, `vector`, `wait`, `num_gangs`, `num_workers`, `vector_length`, `async`, `if`, and `self`.
- Dependencies visible in the checks: CIR integer/boolean lowering (`cir.load`, `cir.const`, `cir.cast int_to_bool`, `cir.add`, `cir.cmp`), MLIR/OpenACC attribute encodings (`#acc.device_type<...>`, `defaultAttr`, `collapseDeviceType`), and data-clause ops (`acc.deviceptr`, `acc.nocreate`, `acc.present`, `acc.attach`, `acc.delete`, `acc.detach`).
- Integration role: acts as a conformance-style test for clause-to-IR translation, especially device-type-specific clause replication/merging and the distinction between construct-level state (`acc.parallel/serial/kernels`) and loop-level state (`acc.loop combined(...)`). The data-clause half also checks lifetime cleanup ordering after combined constructs.
- Behavioral details worth studying: `kernels` uses `acc.terminator` while `parallel/serial` use `acc.yield`; scalar expressions are normalized through `builtin.unrealized_conversion_cast`; repeated device-specific clauses expand into parallel attribute/value lists; and some clauses are auto-inserted when omitted (`independent` for `parallel`, `auto_` for `kernels`, `seq` for `serial`).
- Risks/maintenance notes: the test is intentionally exhaustive but very brittle because it matches exact op ordering and attribute spelling. Its size also makes failures noisy and can hide which clause family regressed. Because it is check-driven rather than semantic, it mainly protects CIR surface form, not runtime behavior.
