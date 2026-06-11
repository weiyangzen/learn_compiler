# Research: sources/llvm-project/clang/test/OpenMP/declare_reduction_codegen_in_templates.cpp

Source group: `group-005847-492f56704025`
Grouped report: `Docs/researches/groups/group-005847-492f56704025_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_reduction_codegen_in_templates.cpp`
- Purpose: regression test that a declare-reduction inside a function template using standard-library-like templates still lowers and participates in parallel reduction codegen.
- Important symbols/config: fake `std::initializer_list`, `std::d`, `std::f`, function template `foo(g,h)`, reduction id `j` on `std::d<a,double>`.
- Dependencies: template parsing/instantiation, lambda expression in combiner (`[]{}()`), OpenMP parallel reduction lowering.
- Integration role: narrow coverage for reductions declared in templated contexts with dependent types rather than built-in examples.
- Risks/study notes: minimal by design; useful as a crash/regression test for dependent type handling more than for ABI shape.
