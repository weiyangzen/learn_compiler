# Research: sources/llvm-project/clang/test/AST/ast-print-openacc-set-construct.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-openacc-set-construct.cpp`
Covers canonical printing for the OpenACC `set` directive. It tests combinations of `default_async(Int)`, `if(...)`, `device_type(...)`, and `device_num(Int)`; integration role is narrow runtime-control coverage, and the main risk is clause ordering drift.
