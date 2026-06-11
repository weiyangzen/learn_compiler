# Research: sources/llvm-project/clang/test/Analysis/clang-suppress/template-methods.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/clang-suppress/template-methods.cpp`
Tests suppression on templated member functions in both non-template and template classes, including out-of-line definitions and template-template parameters. Key symbols are `TemplateClassWithTemplateOOLMethod`, `Box`, `SuppressedBox`, `SuppressedAdaptor`, and `UnsuppressedAdaptor`; it checks that declaration-only attributes on an out-of-line method are ignored unless repeated on the definition. Integration role: separates lexical suppression of the adaptor from independent suppression of the contained template type.
