# Research: sources/llvm-project/clang-tools-extra/clang-tidy/portability/PortabilityTidyModule.cpp

## Purpose
This module file registers the portability clang-tidy checks with the clang-tidy module registry. It connects check names to implementation classes and exposes the module through static registration. The file is 52 lines long in this checkout.

## Important APIs/data structures
- includes `"../ClangTidy.h"`, `"../ClangTidyModule.h"`, `"AvoidPragmaOnceCheck.h"`, `"NoAssemblerCheck.h"`, `"RestrictSystemIncludesCheck.h"`, `"SIMDIntrinsicsCheck.h"`, `"StdAllocatorConstCheck.h"`, `"TemplateVirtualMemberFunctionCheck.h"`
- declares `class PortabilityModule : public ClangTidyModule`
- stores state/configuration fields: `volatile int PortabilityModuleAnchorSource = 0;`
- uses `ClangTidyCheckFactories` to bind check names to constructors.

## Control flow
- registers `portability-no-assembler` as `NoAssemblerCheck`

## Dependencies
- source-level include dependency `"../ClangTidy.h"`
- source-level include dependency `"../ClangTidyModule.h"`
- source-level include dependency `"AvoidPragmaOnceCheck.h"`
- source-level include dependency `"NoAssemblerCheck.h"`
- source-level include dependency `"RestrictSystemIncludesCheck.h"`
- source-level include dependency `"SIMDIntrinsicsCheck.h"`
- source-level include dependency `"StdAllocatorConstCheck.h"`
- source-level include dependency `"TemplateVirtualMemberFunctionCheck.h"`

## Integration points
- registers `portability-no-assembler` as `NoAssemblerCheck`
- registers the module with `ClangTidyModuleRegistry::Add` so clang-tidy can discover it at startup or plugin load.
- defines an anchor variable to force linker retention of the module registration object.

## Risks
- main risk is drift between the declaration/build glue and the paired implementation or module registration.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/portability/PortabilityTidyModule.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
