# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseStructuredBindingCheck.h

## Purpose
Declares `UseStructuredBindingCheck`, a C++17 modernize check for pair decomposition.

## Important APIs/Data Structures
The class derives from `ClangTidyCheck`, has an inline constructor, and overrides matcher registration, diagnostics, and language support.

## Control Flow
The header is intentionally minimal; all custom matching and rewrite logic lives in the `.cpp`.

## Dependencies
Depends only on `ClangTidyCheck`.

## Integration Points
Integrated through clang-tidy module registration and gated to C++17 because structured bindings require that language mode.

## Risks
No traversal override is declared here, so behavior follows the default traversal for this check.

## Test/Build Signals
Build/test signals should verify the header stays in sync with implementation signatures and C++17 gating.
