# Research: sources/llvm-project/clang/test/SemaCXX/enable_if-nested-call-with-valuedependent-param.cpp

Source group: `group-006072-c8e5acb67a61`
Grouped report: `Docs/researches/groups/group-006072-c8e5acb67a61_research.md`

## `sources/llvm-project/clang/test/SemaCXX/enable_if-nested-call-with-valuedependent-param.cpp`
- Purpose: crash regression for `enable_if` constant-evaluation/substitution with nested calls and value-dependent arguments.
- Important configuration: `-std=c++14`, no `-verify` expectations because success is “does not crash”.
- Important symbols: `kaboom` with unconditional `enable_if(true, "")`, `A::foo()`, template `B<int>::bar()` calling `kaboom(kaboom(0.0,1.0), f.foo())`.
- Dependencies/integration: specifically exercises `CheckEnableIf`, `EvaluateWithSubstitution`, and `ExprConstant` temporary/parameter-slot bookkeeping during nested evaluation.
- Risks: easy to overlook because semantically trivial; the value is in preserving evaluator invariants when bailing out of partially-dependent expressions.
- Study notes: the comment block is the key artifact here; it documents the failing evaluator state machine much better than the code alone.
