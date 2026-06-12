# Research: sources/llvm-project/clang-tools-extra/clang-tidy/altera/AlteraTidyModule.cpp

## Purpose
registers Altera FPGA/OpenCL clang-tidy checks and the module anchor.

## Important APIs/Data Structures
- `AlteraModule : ClangTidyModule`
- `addCheckFactories`
- `IdDependentBackwardBranchCheck as altera-id-dependent-backward-branch`
- `KernelNameRestrictionCheck as altera-kernel-name-restriction`
- `SingleWorkItemBarrierCheck as altera-single-work-item-barrier`
- `StructPackAlignCheck as altera-struct-pack-align`
- `UnrollLoopsCheck as altera-unroll-loops`

## Control Flow
Module initialization enters `addCheckFactories()`, registers each user-facing check name with `ClangTidyCheckFactories`, and uses a static `ClangTidyModuleRegistry::Add` plus anchor variable so the linker preserves registration.

## Dependencies
Direct includes: `"../ClangTidy.h"`, `"../ClangTidyModule.h"`, `"IdDependentBackwardBranchCheck.h"`, `"KernelNameRestrictionCheck.h"`, `"SingleWorkItemBarrierCheck.h"`, `"StructPackAlignCheck.h"`, `"UnrollLoopsCheck.h"`.

## Integration Points
Integrated through `ClangTidyModuleRegistry`; `.clang-tidy` configurations and lit tests refer to the registered check names in this file.

## Risks
matcher precision is the main risk: broad patterns cause noise and narrow patterns miss real cases.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: paired implementation tests instantiate this declaration and keep module registration valid.
