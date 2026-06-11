# Research: sources/llvm-project/clang/examples/PrintFunctionNames/PrintFunctionNames.cpp

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/examples/PrintFunctionNames/PrintFunctionNames.cpp`
Example AST plugin printing top-level `NamedDecl` spellings and optionally forcing delayed template parsing for selected functions. Important pieces are `PrintFunctionsConsumer`, `ParsedTemplates`, `HandleTranslationUnit` with `RecursiveASTVisitor`, and `ParseArgs`, which demonstrates plugin arg parsing, custom diagnostics, and help text. Integration role is showing both top-level decl callbacks and delayed-template interaction with `Sema`; risk is direct access to `LateParsedTemplateMap`, which is tightly coupled to Clang internals.
