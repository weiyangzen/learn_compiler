# Research: sources/llvm-project/clang/test/AST/ast-print-openacc-update-construct.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-openacc-update-construct.cpp`
Tests AST printing for `#pragma acc update` with `self/host/device` targets. Important clauses are `if_present`, `if`, `async`, multiple `wait(...)` forms, `device_type/dtype`, and list-item syntax including array sections; this locks printer behavior for update directives, with risk around multi-part wait clause formatting.
