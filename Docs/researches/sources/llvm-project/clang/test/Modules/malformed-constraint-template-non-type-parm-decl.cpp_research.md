# Research: sources/llvm-project/clang/test/Modules/malformed-constraint-template-non-type-parm-decl.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/malformed-constraint-template-non-type-parm-decl.cpp`
Purpose/role: verifies malformed C++20 module interfaces still serialize/import enough AST to avoid crashes and preserve invalid template structure. Important symbols/configuration: module `mod`, concept `ReferenceOf`, invalid `constexpr struct angle`, invalid constrained NTTP function templates `cos` and `tan`, `-fallow-pcm-with-compiler-errors`, and AST dump checks marking imported declarations `invalid`. Dependencies/integration: explicit interface and reduced-interface builds are both exercised. Risks/study notes: good study file for “error-tolerant PCM” behavior.
