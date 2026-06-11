# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/atomic-update.cpp

Source group: `group-005070-771707a6b92c`
Grouped report: `Docs/researches/groups/group-005070-771707a6b92c_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/atomic-update.cpp`
- Purpose: validates CIR lowering for `#pragma acc atomic update` across integer, unsigned, float, compound assignment, binary ops, method calls, and `if` clauses.
- Important symbols/configuration: `HasOps` provides `operator float()` and `thing()`; `use(...)` checks update regions for `++x`, `y++`, `f--`, `x += f`, `f /= y`, `y = y * ops.thing()`, `x = ops.thing() | x`, and guarded `f = f - ops`.
- Dependencies: CIR arithmetic ops with type-sensitive behavior (`cir.inc` signed vs unsigned, `cir.dec` on float, casts between ints/floats), `cir.call` for member/operator invocations, and `acc.atomic.update`/`acc.yield`.
- Integration role: broad semantic coverage for the “update recipe” form where OpenACC lowering creates an update block taking the old value and yielding the new one.
- Risks: exact SSA naming/order makes the test sensitive to canonicalization; one check references `%[[INT_TO_F]]` in the `x = ops.thing() | x` case from earlier context, so the test is structurally fragile if check scoping changes.
- Study notes: this file makes the update recipe pattern explicit: block arg -> temp alloca -> expression rewrite -> final `acc.yield`; conditional atomic update uses a prior `int_to_bool`/`unrealized_conversion_cast` pipeline.
