# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-function-attr.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-function-attr.cpp`
Purpose: validates propagation of `[[clang::unsafe_buffer_usage]]` on functions, methods, operators, constructors, specializations, variadics, and virtual dispatch. Key behaviors: callers of annotated functions warn; virtual dispatch respects annotation on the dynamic target signature; member initializers and default field initializers can surface warnings; functions already marked unsafe suppress interior raw-buffer warnings. Integration role is API-level tainting: marking a function unsafe should cause use-site warnings without requiring flow analysis at each call. Risks/study notes: aggregate initialization has several `FIXME` precision gaps.
