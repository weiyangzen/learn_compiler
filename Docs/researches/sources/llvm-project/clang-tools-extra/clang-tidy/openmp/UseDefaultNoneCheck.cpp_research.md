# Research: sources/llvm-project/clang-tools-extra/clang-tidy/openmp/UseDefaultNoneCheck.cpp

## Purpose
Implements `openmp-use-default-none`, recommending `default(none)` on OpenMP directives that allow a default clause.

## Important APIs/Data Structures
Important APIs are OpenMP directive/clause matchers, `OMPDefaultClause`, `isAllowedToContainClauseKind`, `isNoneKind`, and OpenMP clause-name helpers.

## Control Flow
Matcher finds directives that either lack a default clause or have a default clause not set to none. `check` diagnoses the directive and emits a note at the existing non-none clause when present.

## Dependencies
Depends on OpenMP AST clause/statement headers and AST matchers.

## Integration Points
Registered by `OpenMPTidyModule` and gated to OpenMP language mode.

## Risks
Risk is directive coverage depending on `isAllowedToContainClauseKind`; no fix-it is provided for insertion or replacement.

## Test/Build Signals
Tests should cover missing default, default(shared/private/firstprivate as applicable), default(none), unsupported directives, and note locations.
