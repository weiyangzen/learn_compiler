# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/symbolizer/CMakeLists.txt

## Purpose
This CMake file builds per-architecture internal symbolizer object files for sanitizer_common.

## Important APIs/Data Structures
It iterates over `SANITIZER_COMMON_SUPPORTED_ARCH`, calls `get_target_flags_for_arch()`, creates a working directory, adds a custom command producing `RTSanitizerCommonSymbolizerInternal.<arch>.o`, and adds `RTSanitizerCommonSymbolizerInternalObj.<arch>` targets.

## Control Flow
For each architecture, CMake prepares a build directory and runs `scripts/build_symbolizer.sh` with `FLAGS` and `CLANG` environment variables. The generated object is then attached as imported object content for the corresponding sanitizer_common symbolizer target.

## Dependencies
It depends on compiler-rt CMake helper functions, `sanitizer_wrappers.cpp`, `sanitizer_symbolize.cpp`, `scripts/build_symbolizer.sh`, `LLVM_TOOLS_BINARY_DIR}/clang`, and arch-specific target flags.

## Integration Points
The produced internal symbolizer object is linked into sanitizer_common test/runtime libraries that need in-process LLVM symbolization.

## Risks
The custom command has a heavyweight nested build dependency and is sensitive to tool paths, arch flags, and script behavior. Missing imported-target setup would prevent later sanitizer targets from finding the object.

## Test/Build Signals
Build signals are custom target creation per supported arch and successful generation of `RTSanitizerCommonSymbolizerInternal.<arch>.o` under the CMake binary directory.
