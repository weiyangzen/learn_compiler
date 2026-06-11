# Research: sources/llvm-project/clang/include/clang/Basic/OpenMPKinds.h

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/OpenMPKinds.h`
- Frontend-facing OpenMP enum/type layer built partly on LLVM’s `OMPConstants`.
- Important symbols:
  - `using OpenMPDirectiveKind = llvm::omp::Directive;`
  - `using OpenMPClauseKind = llvm::omp::Clause;`
  - Many local enums generated from `OpenMPKinds.def`: schedule/depend/map/defaultmap/device/order/reduction/bind/allocate/threadset/etc.
  - Small helper structs: `OpenMPScheduleTy`, `OMPInteropInfo`.
  - Rich classification/query API for directives and clauses: loop/worksharing/tasking/parallel/target/teams/simd/distribute/transformation/capturing/executable/informational/nesting checks.
- Dependencies/configuration:
  - Depends on `LangOptions`, LLVM sequence/string support, and `llvm/Frontend/OpenMP/OMPConstants.h`.
  - `llvm::enum_iteration_traits` is specialized for `OpenMPDefaultmapClauseKind`.
- Integration role:
  - Shared semantic vocabulary and helper predicates for parser, sema, CodeGen, and diagnostics.
- Risks:
  - Mixes LLVM-owned directive/clause enums with Clang-owned subkind enums; updates require coordination across projects.
  - Many helper predicates encode spec logic; subtle mistakes here can affect large swaths of OpenMP handling.
- Study notes:
  - Treat this as the semantic index of OpenMP support; the declaration list hints at the major directive families Clang cares about.
