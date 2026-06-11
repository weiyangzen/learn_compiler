# Research: sources/llvm-project/clang/test/AST/ast-dump-template-name.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-template-name.cpp`
Purpose: verifies AST dump handling of template names in qualified, dependent, and substituted contexts for alias templates. Key symbols are alias `N`, `qualified::TestQualified`, `dependent::B::TestDependent`, and `subst::TestSubst`, which force `TemplateArgument template`, dependent `NestedNameSpecifier`, and substitution metadata to appear. Study note: useful for understanding how Clang preserves sugar around template names; risk is tied to subtle `TemplateName` dump formatting.
