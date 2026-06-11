# Research: sources/llvm-project/clang/test/Index/copy-assignment-operator.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/copy-assignment-operator.cpp`
Purpose: type-printing regression for recognizing which `operator=` overloads count as copy-assignment operators, including template class cases. Integration/risk: it relies on `c-index-test -test-print-type` annotations like `(copy-assignment operator)`, so semantic classification rules are the main contract here.
