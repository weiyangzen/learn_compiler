# Research: sources/llvm-project/bolt/lib/RuntimeLibs/CMakeLists.txt

## Purpose

This CMake file defines the `LLVMBOLTRuntimeLibs` library target for BOLT runtime-library support code. It collects the C++ implementations that know how to locate, validate, and link BOLT runtime archives such as instrumentation and hugify support into rewritten binaries.

## Important APIs and Data Structures

- `LLVM_LINK_COMPONENTS` lists LLVM components needed by the target: `BinaryFormat`, `JITLink`, `MC`, `Object`, and `Support`.
- `add_llvm_library(LLVMBOLTRuntimeLibs ...)` creates the BOLT runtime support library from:
  - `RuntimeLibrary.cpp`
  - `HugifyRuntimeLibrary.cpp`
  - `InstrumentationRuntimeLibrary.cpp`
- `NO_EXPORT` keeps the target internal to the LLVM build.
- `DISABLE_LLVM_LINK_LLVM_DYLIB` prevents linking this target through the monolithic LLVM dylib path.
- `target_link_libraries` adds private dependencies on `LLVMBOLTCore`, `LLVMBOLTPasses`, and `LLVMBOLTUtils`.

## Control Flow

CMake first sets the LLVM component list that should be linked for this directory's target. It then declares the `LLVMBOLTRuntimeLibs` library and its source files. Finally, it attaches private BOLT library dependencies that runtime support implementations need for `BinaryContext`, linker integration, pass/runtime helpers, and utility functions.

## Dependencies

The target depends on LLVM object, binary format, MC, JITLink, and support libraries. It also depends on BOLT core, passes, and utility targets. Within this work item, `HugifyRuntimeLibrary.cpp` is one of the sources compiled into this target.

## Integration Points

- `RewriteInstance.cpp` includes runtime-library headers and installs runtime library objects on `BinaryContext` based on command-line options.
- `HugifyRuntimeLibrary.cpp` and `InstrumentationRuntimeLibrary.cpp` are built here, then linked into the BOLT tool/library that performs rewriting.
- Runtime support relies on linker abstractions from BOLT and LLVM JITLink, so this CMake target must expose the correct component dependencies for link success.

## Risks

- Adding a runtime implementation without listing its source here would compile locally only if included elsewhere; normally the implementation would be missing from `LLVMBOLTRuntimeLibs`.
- Removing required LLVM components can cause unresolved symbols in runtime-library link paths, especially around object parsing, MC streaming, or JITLink.
- Making dependencies public unnecessarily could expand downstream coupling; making required dependencies absent or too narrow can break incremental builds.

## Test and Build Signals

- Build signal: successful configuration and linking of `LLVMBOLTRuntimeLibs`.
- Link failures in BOLT runtime-library code are the main feedback for missing `LLVM_LINK_COMPONENTS` or `target_link_libraries` entries.
- Runtime feature tests for `-instrument` and `-hugify` indirectly validate that this target includes the needed implementations.
