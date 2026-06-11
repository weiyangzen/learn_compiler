# Research: sources/llvm-project/clang/test/PCH/cxx11-statement-attributes.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx11-statement-attributes.cpp`
Purpose: imports the statement-attribute template header and confirms warning emission on instantiation still references the header lines. Important symbol is `g(int n) { f<1>(n); }`. Dependencies/integration: instantiation-time warning generation from PCH-resident statement attributes. Risk/study note: this is a diagnostics location test more than a semantic one.
