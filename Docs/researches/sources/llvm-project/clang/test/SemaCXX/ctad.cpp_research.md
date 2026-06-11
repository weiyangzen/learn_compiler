# Research: sources/llvm-project/clang/test/SemaCXX/ctad.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ctad.cpp`
Purpose: CTAD regression suite covering parenthesized declarations, deduced class template specializations as NTTPs, alias-template CTAD, pack-based deduction guides, and non-type template parameters derived from values or `requires` expressions. Important namespaces are `GH39811`, `GH64347`, `GH123591*`, `GH127539`, `GH129077`, `GH129620`, `GH129998`, `GH136624`, and `GH131342`. Integration role is parser disambiguation plus deduction-guide generation across alias and NTTP contexts; risk is high for corner-case diagnostics like forming pointers to deduced specializations.
