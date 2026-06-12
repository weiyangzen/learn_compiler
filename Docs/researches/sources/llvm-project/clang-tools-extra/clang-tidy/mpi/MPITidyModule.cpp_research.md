# Research: sources/llvm-project/clang-tools-extra/clang-tidy/mpi/MPITidyModule.cpp

## Purpose
Registers MPI-specific clang-tidy checks with the clang-tidy module registry.

## Important APIs/Data Structures
Important APIs are `ClangTidyModule`, `ClangTidyCheckFactories`, `registerCheck`, `ClangTidyModuleRegistry::Add`, and the linker anchor `MPIModuleAnchorSource`.

## Control Flow
`MPIModule::addCheckFactories` registers `mpi-buffer-deref` and `mpi-type-mismatch`; static registration publishes the module at load time.

## Dependencies
Depends on core clang-tidy module headers and the two local check headers.

## Integration Points
Integration point is the module registry; without this file linked, the MPI checks are not discoverable by name.

## Risks
Risk is mostly registration drift: names must match documentation/tests and CMake must include all check sources.

## Test/Build Signals
Build/test signals include module anchor linkage and clang-tidy listing/running both MPI check names.
