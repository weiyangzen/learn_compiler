# Research: sources/llvm-project/clang-tools-extra/clang-tidy/ClangTidyForceLinker.h

## Purpose
`ClangTidyForceLinker.h` forces statically linked clang-tidy modules to be pulled into the final binary so their registry initializers run.

## Important APIs/Data Structures
The file declares one `extern volatile int <Module>AnchorSource` per module and defines a `[[maybe_unused]] static int <Module>AnchorDestination` initialized from it. Feature macros gate custom-query and static-analyzer-dependent module anchors.

## Control Flow
Including the header creates ODR-use-like references to each anchor source. Linkers then retain the object files defining those anchors, which lets each module file run its static `ClangTidyModuleRegistry::Add` registration.

## Dependencies
It depends on generated `clang-tidy-config.h` for feature macros and on every referenced module object defining the matching anchor symbol.

## Integration Points
This header integrates the build/link layer with `ClangTidyModuleRegistry`; without it, static library dead-stripping could omit modules even though the registry is queried at runtime.

## Risks
Anchor names must stay synchronized with module implementation files. Feature macro mismatches can reference unavailable symbols or omit desired modules. The pattern deliberately uses global/static initialization, so link behavior is platform/toolchain-sensitive.

## Test/Build Signals
Build/link success of the clang-tidy binary is the main signal. Runtime validation is that checks from all linked modules appear in `getAllChecksAndOptions()` or `clang-tidy -list-checks`.

