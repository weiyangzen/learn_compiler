# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-cxx11.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-cxx11.cpp`
Purpose: umbrella MS C++11 mangling suite. It covers function-type cv/ref qualifiers, `auto`, `char16_t`/`char32_t`, lvalue/rvalue refs, `nullptr_t`, enum underlying types, local lambdas/statics, literal operators, variadic packs, alias templates, unnamed types/enums, `__unaligned`, and inconsistent tag kinds; one run also checks debug-info names. Integration role: broad compatibility bed across MSVC 2013/2015 behavior. Risk: local-scope numbering and unnamed-type naming are the most fragile areas.
