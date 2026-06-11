# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_template_3.cpp

Source group: `group-005019-3fcbed376be5`
Grouped report: `Docs/researches/groups/group-005019-3fcbed376be5_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_template_3.cpp`
Purpose: regression for PR47655 around template variants with dependent constructions that would be ill-formed only if instantiated. Key symbols are template `S<T>`, the specialized variant overloads taking `S<T>`, and the `special` function proving an actually-instantiated dependent variant path works. Dependencies/integration: the RUN lines split C++11/14 and C++17+ because move-construction and temporary materialization differ in the AST, especially for `S<int>(0, 0)` in `test()`. Risks/study notes: protects against premature semantic checking of never-instantiated variant bodies and against AST drift across language modes.
