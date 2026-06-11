# Research: sources/llvm-project/clang/test/OpenMP/task_member_call_codegen.cpp

Source group: `group-005980-d945de2391bf`
Grouped report: `Docs/researches/groups/group-005980-d945de2391bf_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_member_call_codegen.cpp`
- Purpose: IR regression for invoking a non-static member function from inside a task.
- Important configuration: checked with both legacy codegen and `-fopenmp-enable-irbuilder`; `-fopenmp-simd` ensures no runtime emission.
- Symbols/dependencies: class `a` with method `b()`, local object `d`, task private-mapping helper, and task entry calling `_ZN1a1bEv`.
- Integration role: ensures `this`/object capture is lowered correctly for task bodies and that IRBuilder and non-IRBuilder paths agree.
- Risks/study notes: helpful when debugging task captures of class objects or regressions between old CGOpenMPRuntime codegen and IRBuilder.
