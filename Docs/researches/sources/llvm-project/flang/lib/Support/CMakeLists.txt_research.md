# Research: sources/llvm-project/flang/lib/Support/CMakeLists.txt

## Purpose
Defines the `FortranSupport` library and generates `VCSVersion.inc` so version APIs can report LLVM/Flang repository metadata.

## Important APIs/Data Structures
Important CMake objects are `version_inc`, `generate_vcs_version_script`, `llvm_vc`, `flang_vc`, and the `FortranSupport` target. It optionally applies `FLANG_VENDOR` as a compile definition for `Version.cpp`.

## Control Flow
CMake locates VCS marker files, configures a custom command that runs LLVM's version-generation script, marks the generated include as generated/header-only, then creates `FortranSupport` from support source files plus the generated include.

## Dependencies
Depends on LLVM CMake helpers, `LLVM_MAIN_SRC_DIR`, `FLANG_SOURCE_DIR`, `LLVM_CMAKE_DIR`, `LLVM_APPEND_VC_REV`, and MLIR/LLVM Support libraries. It links LLVM Support and MLIR IR/Support.

## Integration Points
Every Flang tool and many libraries consume `FortranSupport`; generated version data integrates with `Version.cpp` and install/build metadata. This CMake file is the authoritative build membership list for the support sources in this work item.

## Risks
Risks include stale VCS dependencies causing version strings not to update, incorrect vendor quoting, missing generated include ordering, or library membership drift when support files are added or removed.

## Test/Build Signals
Build signals are creation of `VCSVersion.inc`, successful `FortranSupport` compilation, and downstream tools linking. Version tests and `flang --version` style checks expose configuration mistakes.
