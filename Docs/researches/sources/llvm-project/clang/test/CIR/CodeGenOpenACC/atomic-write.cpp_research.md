# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/atomic-write.cpp

Source group: `group-005070-771707a6b92c`
Grouped report: `Docs/researches/groups/group-005070-771707a6b92c_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/atomic-write.cpp`
- Purpose: checks `#pragma acc atomic write` lowering for computed RHS expressions, external calls, conditional writes, and user-defined scalar conversion.
- Important symbols/configuration: extern `condition` and `do_thing` are used to force call lowering; `ConvertsToScalar::operator float()` covers class-to-scalar assignment; `use(...)` tests `x = y * f`, `y = do_thing(f)`, guarded `f = do_thing(x)`, and `f = cts`.
- Dependencies: CIR call lowering, numeric casts across `u32i`, `float`, and `double`, OpenACC `acc.atomic.write`, plus `builtin.unrealized_conversion_cast` for the `if` clause.
- Integration role: isolates the pure write form from update/capture semantics and confirms RHS evaluation happens before emitting `acc.atomic.write`.
- Risks: does not explore aliasing or side-effect ordering beyond simple call structure; assumes precise cast op selection (`float_to_int`, `floating`) and exact statement order.
- Study notes: compared with `atomic-update.cpp`, this file demonstrates when lowering can avoid an update region entirely and emit a single `acc.atomic.write`.
