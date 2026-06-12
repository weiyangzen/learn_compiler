# Research: sources/llvm-project/clang-tools-extra/clang-tidy/linuxkernel/LinuxKernelTidyModule.cpp

## Purpose
Registers clang-tidy checks that are specific to Linux kernel coding rules.

## Important APIs/Data Structures
Defines a private `LinuxKernelModule` subclass of `ClangTidyModule`, overrides `addCheckFactories`, registers `MustCheckErrsCheck` as `linuxkernel-must-check-errs`, and defines `LinuxKernelModuleAnchorSource` to force linkage.

## Control Flow
At static initialization, `ClangTidyModuleRegistry::Add` inserts the module into clang-tidy's registry. During clang-tidy option resolution, `addCheckFactories` contributes the Linux kernel check factory.

## Dependencies
Depends on `ClangTidy.h`, `ClangTidyModule.h`, and `MustCheckErrsCheck.h`. It uses clang-tidy's module registry and check factory APIs.

## Integration Points
This is the integration point between the compiled library and clang-tidy's runtime check lookup. The anchor variable ensures the object is retained by the linker.

## Risks
A wrong check name would break user configuration while still compiling. Removing the anchor can make the module disappear under static linking.

## Test/Build Signals
Build signal is linkage of `clangTidyLinuxKernelModule`. Runtime tests can confirm that `-checks=linuxkernel-must-check-errs` resolves and runs.
