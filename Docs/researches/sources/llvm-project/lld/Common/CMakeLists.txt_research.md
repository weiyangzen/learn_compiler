# Research: sources/llvm-project/lld/Common/CMakeLists.txt

## Purpose
This CMake file defines how the `lldCommon` support library is built and how the generated `VCSVersion.inc` header is produced. It assembles common utility sources shared by all lld drivers and wires in LLVM components and support libraries needed by those utilities.

## Important APIs/Data Structures
The build logic uses `find_first_existing_vc_file` to locate version-control metadata for LLVM and LLD, configures `version_inc`, and invokes LLVM's `GenerateVersionFromVCS.cmake` to produce `VCSVersion.inc`. `add_lld_library(lldCommon ...)` lists common source files, header include roots, LLVM link components, pthread/atomic link libraries, and the `intrinsics_gen` dependency.

## Control Flow
CMake first determines VCS inputs and whether to append LLD-specific revision data. It then creates a custom command for `VCSVersion.inc`, marks the generated file as generated/header-only, and defines `lldCommon` with the generated header included as a source.

## Dependencies
This file depends on LLVM CMake helper functions, `LLVM_CMAKE_DIR`, `LLVM_MAIN_SRC_DIR`, `LLD_SOURCE_DIR`, optional forced VCS revision/repository variables, LLVM component libraries, and platform pthread/atomic libraries.

## Integration Points
`Version.cpp` includes the generated `VCSVersion.inc`. Every lld driver links against `lldCommon` for shared argument, diagnostic, filesystem, memory, timer, driver dispatch, DWARF, string, and version utilities.

## Risks
Incorrect VCS dependency detection can leave stale version strings. Omitting a source from `lldCommon` breaks downstream driver links. Component list drift can surface as unresolved symbols when common utilities start using new LLVM APIs.

## Test/Build Signals
Build configuration should regenerate `VCSVersion.inc` when VCS metadata changes, compile all listed common sources, and link `lldCommon` with its LLVM components. Packaging or out-of-tree builds should verify generated-header paths and forced revision variables.
