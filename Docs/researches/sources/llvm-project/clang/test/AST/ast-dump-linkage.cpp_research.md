# Research: sources/llvm-project/clang/test/AST/ast-dump-linkage.cpp

Source group: `group-005018-3e5835c8c185`
Grouped report: `Docs/researches/groups/group-005018-3e5835c8c185_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-linkage.cpp`
- **Purpose:** Exhaustive AST-dump regression for C++ linkage classification across aliases, unnamed/named tags, enums, decomposition declarations, variable templates, local `extern` redecls, friends, member declarations, nested types, and namespace aliases.
- **Important symbols/config:** `%clang_cc1 -ast-dump -std=c++2c`; heavy `FileCheck` coverage for `external-linkage`, `internal-linkage`, `implicit-inline`, `friend_undeclared`, `owns_tag`, `VarTemplateSpecializationDecl`, `BindingDecl`, `CXXMethodDecl`, and `NamespaceAliasDecl`.
- **Dependencies/integration:** Self-contained except for a local `std::initializer_list` stub enabling structured binding of `{3,4}`. This file exercises Clang AST printing rather than semantic codegen; it is tied directly to AST node spelling and linkage rules.
- **Risks/study notes:** Multiple `FIXME`s mark known mismatches or duplication in dumps: unnamed-enum linkage, duplicate `BindingDecl`/`VarTemplateSpecializationDecl`, consteval linkage questions, and friend declarations being printed with linkage even though they do not bind names.
