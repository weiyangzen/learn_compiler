# Research: sources/llvm-project/clang/test/Index/deletion.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/deletion.cpp`
Purpose: type-printing regression for deleted methods and constructors. Integration/risk: it checks `(unavailable)` and `(deleted)` flags plus constructor classification (`default constructor`, `converting constructor`), so semantic flags on cursors are the main contract.
