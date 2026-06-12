# Research: sources/llvm-project/clang-tools-extra/clang-tidy/zircon/ZirconTidyModule.cpp

## Purpose
`ZirconTidyModule.cpp` registers the Zircon clang-tidy module, currently exposing a Zircon-named alias for the Fuchsia temporary-objects check.

## Important APIs/data structures
- `ZirconModule` derives from `ClangTidyModule`.
- `addCheckFactories()` registers `fuchsia::TemporaryObjectsCheck` as `zircon-temporary-objects`.
- `ClangTidyModuleRegistry::Add<ZirconModule>` performs static module registration.
- `ZirconModuleAnchorSource` forces the object file to link and run static registration.

## Control flow
At static initialization, the registry entry adds the module with a description noting deprecation in LLVM 24. When clang-tidy asks the module for factories, it registers the single check name.

## Dependencies
The file depends on clang-tidy module registry APIs and `../fuchsia/TemporaryObjectsCheck.h`.

## Integration points
Users enabling `zircon-temporary-objects` get the Fuchsia temporary-objects implementation through this compatibility module. The CMake target links the needed Fuchsia module and utilities.

## Risks
The module is marked deprecated, so consumers should expect migration pressure. Because it delegates to a Fuchsia check, behavior changes in that check affect Zircon users.

## Test/build signals
Build and link of `clangTidyZirconModule` confirm registration symbols. clang-tidy tests can check that `zircon-temporary-objects` is recognized and instantiates the expected check.
