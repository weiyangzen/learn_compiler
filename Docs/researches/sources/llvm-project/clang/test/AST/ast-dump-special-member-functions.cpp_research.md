# Research: sources/llvm-project/clang/test/AST/ast-dump-special-member-functions.cpp

Source group: `group-005028-71404d51c3e4`
Grouped report: `Docs/researches/groups/group-005028-71404d51c3e4_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-special-member-functions.cpp`
- Purpose: focused regression suite for `CXXRecordDecl` special-member-function property flags as printed in AST dumps.
- Important symbols/config: many tiny structs each isolate one property of default ctor, copy/move ctor, copy/move assignment, and destructor; checks target flags like `trivial`, `non_trivial`, `user_provided`, `user_declared`, `needs_implicit`, `defaulted_is_constexpr`, `has_const_param`, `needs_overload_resolution`, `exists`, `irrelevant`.
- Dependencies: C++17 special-member analysis, AST dump flag formatting, inheritance and deleted-member rules.
- Integration role: acts as a matrix test for Clang’s record semantic analysis as surfaced through the AST dumper, not through diagnostics or codegen.
- Risks: broad semantic surface with many near-duplicate cases; comments already show known gaps (`FIXME: exists`, `FIXME: defaulted_is_deleted`), so expected behavior is incomplete and may evolve.
- Study notes: good reference for mapping language rules to `DefinitionData`/special-member flags; the `DeletedDestructor`-based cases are the main probes for overload-resolution-dependent status.
