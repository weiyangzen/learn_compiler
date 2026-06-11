# Research: sources/llvm-project/clang/test/AST/ast-dump-linkage-internal.cpp

Source group: `group-005017-87b6d30f72cd`
Grouped report: `Docs/researches/groups/group-005017-87b6d30f72cd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-linkage-internal.cpp`
- Purpose: exhaustive AST-dump study of internal linkage propagation in an unnamed namespace under `c++2c`.
- Important symbols/configuration: covers typedefs/aliases to named and unnamed records/enums, decomposition declarations, variable templates and specializations, block-scope `extern`, function/function-template linkage, friend declarations, static/non-static members, nested classes/templates, and qualified friends inside regular and class-template contexts. Many checks explicitly assert `internal-linkage`, `friend_undeclared`, or implicit-inline markers.
- Integration/risk/study notes: this is both regression coverage and a catalog of current linkage decisions, including multiple documented inconsistencies (`FIXME`s for unnamed namespaces, friend linkage, duplicated `BindingDecl`/template specialization printing, and consteval-linkage questions). High maintenance risk, but excellent for studying Clang’s linkage model boundaries.
