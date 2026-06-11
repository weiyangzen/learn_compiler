# Research: sources/llvm-project/clang/test/CodeGenCXX/regcall.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/regcall.cpp`
Comprehensive `__regcall` test across Linux and Windows 32/64-bit targets, covering mangling, call sites, aggregate lowering, member functions, operators, constructors/destructors, templates, user-defined literals, and complex return/argument cases. The important integration point is target ABI lowering plus symbol naming, and the main risk is that Windows and non-Windows intentionally diverge for ctors/dtors and aggregate passing rules.
