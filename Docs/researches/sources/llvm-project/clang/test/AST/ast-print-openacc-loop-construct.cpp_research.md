# Research: sources/llvm-project/clang/test/AST/ast-print-openacc-loop-construct.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-openacc-loop-construct.cpp`
Printer coverage for the standalone `#pragma acc loop` directive and nested loop-associated clauses. Important cases include `device_type/dtype`, `independent/seq/auto`, `private`, `collapse/tile`, `gang/worker/vector`, reductions, and interaction with enclosing `parallel/kernels/serial` pragmas; this is the loop-only counterpart to the combined-construct test, and it carries several known normalization edge cases such as `gang(i)` printing as `gang(num: i)`.
