# Research: sources/llvm-project/clang/test/AST/ast-dump-decl.cpp

Source group: `group-005015-364933900c8e`
Grouped report: `Docs/researches/groups/group-005015-364933900c8e_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-decl.cpp`
- Purpose: broad regression suite for Clang’s textual AST dumper over declaration-heavy C++ constructs. It checks both structure and key flags/annotations rather than semantic behavior.
- Configuration: primary run uses `%clang_cc1 -std=c++11 -triple x86_64-linux-gnu -fms-extensions -ast-dump -ast-dump-filter Test` with `FileCheck --strict-whitespace`. A serialized PCH path is present but commented with a `FIXME` about differing output, so non-serialized dumping is the enforced path here.
- Important symbols: the file covers `EnumDecl`, `FieldDecl`, `VarDecl` with `nrvo`, `ParmVarDecl` default init, reopened/inline/nested namespaces, using directives/aliases, `TypeAliasDecl`, `TypeAliasTemplateDecl`, `CXXRecordDecl` definition data, method qualifiers (`pure`, `delete`, `throw()`), ctor/dtor dumps, defaulted special members, `StaticAssertDecl`, extensive function/class/variable template instantiation forms, member enums in templates, unresolved using declarations, linkage specs, friend declarations, file-scope asm, comment attachment, constexpr variable templates, and injected-class-name handling.
- Dependencies/integration: depends on Clang AST dump formatting and `FileCheck` regex stability. The checks encode ABI-relevant and semantic flags such as `external-linkage`, `tls_dynamic`, `instantiated_from`, `explicit_instantiation_*`, ctor/dtor triviality, and template argument rendering.
- Risks: very brittle to AST printer wording, source range formatting, and line-number shifts. The commented serialization test shows known divergence between normal and PCH-backed AST dumping. There is also a visible `CHECH` typo in the `TestGH155936` block, which likely leaves one intended assertion inactive.
- Study notes: this is effectively a map of what Clang considers first-class declaration dump features. The most valuable areas are template instantiation state, record `DefinitionData`, enum underlying/scoped forms, friend/canonical template regressions, and comment/default-init attachment behavior.
