# Research: sources/llvm-project/clang/test/Analysis/string.cpp

Source group: `group-005047-113b6c8ceb59`
Grouped report: `Docs/researches/groups/group-005047-113b6c8ceb59_research.md`

## `sources/llvm-project/clang/test/Analysis/string.cpp`
- Purpose: C++ regression tests for CStringChecker robustness around overloads, function-pointer-like callee expressions, temp objects, and non-null-terminated diagnostics.
- Important config/symbols: weird `memcpy` overloads on `S`, variadic `log` template using local function variables `f`/`g` bound to `snprintf`/`sprintf`, and `strlen` on reference/temp-object addresses.
- Dependencies/integration: focuses on AST/callee handling rather than string semantics alone; the checker must ignore incompatible overloads and survive calls through local function variables.
- Risks/study notes: includes an acknowledged false positive for `strlen((char[]){'a', 0})` in C++ temp-object handling. The file is mostly anti-crash and false-positive containment coverage.
