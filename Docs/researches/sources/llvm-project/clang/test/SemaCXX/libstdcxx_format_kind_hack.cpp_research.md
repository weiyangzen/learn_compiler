# Research: sources/llvm-project/clang/test/SemaCXX/libstdcxx_format_kind_hack.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/libstdcxx_format_kind_hack.cpp`
- `Purpose / integration`: Regression for a libstdc++ 15.1 `std::format_kind` variable-template definition that trips a Clang issue (`GH134522`). It ensures Clang’s workaround accepts the syntax.
- `Key points`: With `__GLIBCXX__ 20250513`, `format_kind` is defined via `__primary_template_not_defined(format_kind<_Rg>)`; test expects no diagnostics. The dependency is parser/sema tolerance for this specific primary-template-not-defined idiom.
