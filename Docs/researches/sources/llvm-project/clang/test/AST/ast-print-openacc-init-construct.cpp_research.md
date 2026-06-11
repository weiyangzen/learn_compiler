# Research: sources/llvm-project/clang/test/AST/ast-print-openacc-init-construct.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-openacc-init-construct.cpp`
Small printer regression for `#pragma acc init` forms. It exercises `device_type(*)`, `device_num(Int)`, `if(Int == 5)`, and a concrete device name (`radeon`); role is to lock normalized clause order for runtime-init directives, with low logic complexity but high dependence on exact printer text.
