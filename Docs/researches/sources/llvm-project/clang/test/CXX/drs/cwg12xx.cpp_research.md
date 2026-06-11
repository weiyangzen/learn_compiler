# Research: sources/llvm-project/clang/test/CXX/drs/cwg12xx.cpp

Source group: `group-005092-83e5d8519f24`
Grouped report: `Docs/researches/groups/group-005092-83e5d8519f24_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg12xx.cpp`
Purpose: omnibus regression for several 1200-range CWG issues. The visible cases cover subscript expression value categories (`cwg1213`), `auto(s)->member` parsing and function-return restrictions (`cwg1223`), substitution failure through trailing return types (`cwg1227`), incomplete covariant return types (`cwg1250`), grouped declarations with trailing or deduced returns (`cwg1265`), and bit-field binding in converted constant expressions (`cwg1295`). Integration spans parser, Sema, constant evaluation, and value-category rules across standards.
