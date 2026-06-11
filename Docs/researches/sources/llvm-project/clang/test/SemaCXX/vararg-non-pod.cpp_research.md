# Research: sources/llvm-project/clang/test/SemaCXX/vararg-non-pod.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/vararg-non-pod.cpp`
- Purpose: extensive tests for warnings/errors when non-POD/non-trivial C++ objects flow through variadic functions, methods, blocks, constructors, and `va_arg`.
- Important symbols/config: class `C`, many calling forms (`g`, member `C::g`, static `C::h`, block, functor `D`, ctor `E`), unevaluated contexts, `typeid`, builtin varargs, abstract types, and pointer/member/block indirection arrays.
- Dependencies/integration: language-mode-sensitive POD/trivial rules, format-independent varargs diagnostics, blocks support, and builtin varargs operations.
- Risks/study notes: especially valuable because the diagnostic text changes by language standard and call kind (“function”, “method”, “block”, “constructor”). There are also intentional no-warning cases around `va_start` and evaluated-vs-unevaluated use.
