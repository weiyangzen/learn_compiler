# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/AbseilTidyModule.cpp

## Purpose
`AbseilTidyModule.cpp` registers the Abseil clang-tidy module and its check factories.

## Important APIs/Data Structures
The key type is anonymous `AbseilModule : ClangTidyModule`; the important method is `addCheckFactories()`, which registers named checks such as `abseil-cleanup-ctad`, duration checks, string checks, time checks, status checks, and upgrade checks. The file also declares the static registry entry and defines `AbseilModuleAnchorSource`.

## Control Flow
At static initialization, `ClangTidyModuleRegistry::Add<AbseilModule>` registers the module. When clang-tidy builds factories, it instantiates this module and calls `addCheckFactories()`, adding each Abseil check constructor under its public check name. The anchor symbol lets `ClangTidyForceLinker.h` force this object file into static links.

## Dependencies
It depends on core `ClangTidy.h`, `ClangTidyModule.h`, and every Abseil check header it registers. It also depends on registry static initialization.

## Integration Points
This is the integration point between the Abseil check implementations and global clang-tidy check discovery/execution.

## Risks
The module includes and registers checks beyond this work item; build failures in any listed check can break the module. Check names are user-visible configuration keys. The anchor name must match `ClangTidyForceLinker.h`.

## Test/Build Signals
Build signals include successful `clangTidyAbseilModule` compilation/linking. Runtime signals include Abseil checks appearing in list output and running when enabled by `Checks` filters.

