# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/HeaderGuardCheck.h

## Purpose
Declares the LLVM specialization of the shared header-guard clang-tidy utility.

## Important APIs/Data Structures
`LLVMHeaderGuardCheck` derives from `utils::HeaderGuardCheck`, declares a constructor, disables `#endif` comment suggestions via `shouldSuggestEndifComment`, and overrides `getHeaderGuard`.

## Control Flow
The header has no runtime flow, but it defines the polymorphic hooks used by the base utility when scanning and fixing header guards.

## Dependencies
Depends on `../utils/HeaderGuard.h`, which supplies the common header-guard check implementation.

## Integration Points
Included by the LLVM module and implementation. Its class is registered under `llvm-header-guard`.

## Risks
Changing the override that suppresses endif comments would alter emitted fixes for LLVM style. The guard-generation override is the key compatibility point.

## Test/Build Signals
Build signal is successful linkage with `HeaderGuardCheck.cpp`. Tests for `llvm-header-guard` indirectly exercise this declaration.
