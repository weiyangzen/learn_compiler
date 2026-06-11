# Research: sources/llvm-project/clang/test/AST/ast-print-openacc-compute-construct.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-openacc-compute-construct.cpp`
Covers standalone OpenACC compute constructs (`parallel`, `serial`, `kernels`) printed around `while(true)` bodies instead of loops. Important symbols are simple operands (`i`, `iPtr`, `array`, `arrayPtr`, `SomeB`) used to exercise control, mapping, async/wait, device selection, and reduction clauses; integration-wise this complements the combined-loop test by isolating compute-construct printing, with the same formatting-sensitivity risk.
