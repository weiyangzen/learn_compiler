# Research: sources/llvm-project/bolt/lib/Utils/CMakeLists.txt

## Purpose

`bolt/lib/Utils/CMakeLists.txt` builds the `LLVMBOLTUtils` library and generates the `VCSVersion.inc` header used by BOLT command-line code to expose revision metadata.

## Important APIs and Data Structures

- `find_first_existing_vc_file()` locates VCS metadata for LLVM and BOLT source trees.
- `version_inc` points at `${CMAKE_CURRENT_BINARY_DIR}/VCSVersion.inc`.
- `generate_vcs_version_script` references LLVM's `GenerateVersionFromVCS.cmake`.
- `add_custom_command()` generates `VCSVersion.inc` with BOLT-specific revision names.
- `set_source_files_properties(... GENERATED TRUE HEADER_FILE_ONLY TRUE)` marks the generated include correctly.
- `add_llvm_library(LLVMBOLTUtils ...)` builds `CommandLineOpts.cpp`, `Utils.cpp`, and the generated revision include.

## Control Flow

Configuration starts by locating LLVM and BOLT VCS markers. If append-revision settings are active, it records source directories for version extraction. Explicit `LLVM_VC_REPOSITORY` and `LLVM_VC_REVISION` override the autodetected LLVM source information. A custom command invokes the LLVM version-generation CMake script with BOLT as the requested name and emits `VCSVersion.inc`. The current binary directory is added to the include path so `CommandLineOpts.cpp` can include the generated file. Finally, CMake defines the `LLVMBOLTUtils` target.

## Dependencies

The file depends on LLVM CMake infrastructure, especially `GenerateVersionFromVCS.cmake`, LLVM's `add_llvm_library()` macro, `LLVM_PTHREAD_LIB`, and the Support component. It also depends on the two local source files `CommandLineOpts.cpp` and `Utils.cpp`.

## Integration Points

`LLVMBOLTUtils` provides shared utility code and option definitions used by BOLT tools and libraries. The generated `VCSVersion.inc` is included by `CommandLineOpts.cpp` to populate `llvm::bolt::BoltRevision`.

## Risks

Incorrect VCS variables can produce stale or unknown revision strings. Missing binary-directory include paths will break the generated header include. Since command-line options are centralized in the utility library, target linkage order and duplicate option definitions can affect tools that link `LLVMBOLTUtils`.

## Test and Build Signals

Build signals include successful generation of `VCSVersion.inc`, successful compilation of `CommandLineOpts.cpp` and `Utils.cpp`, and successful linking of `LLVMBOLTUtils` against LLVM Support and pthreads. Packaging or install tests should confirm that generated build-tree headers are not treated as source-tree inputs.
