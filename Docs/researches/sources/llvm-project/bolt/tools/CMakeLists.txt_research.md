# Research: sources/llvm-project/bolt/tools/CMakeLists.txt

## Purpose
This CMake file defines the top-level BOLT tools installation directory and includes each BOLT tool subdirectory.

## Important APIs/data structures
It sets cache variable `BOLT_TOOLS_INSTALL_DIR`, marks it advanced, and calls `add_subdirectory` for `driver`, `llvm-bolt-fuzzer`, `bat-dump`, `merge-fdata`, `heatmap`, and `binary-analysis`.

## Control flow
CMake evaluates the install-dir setting first, then descends into each tool directory in a fixed order.

## Dependencies
It depends on LLVM CMake variables such as `CMAKE_INSTALL_BINDIR` and the subdirectories' own CMake definitions.

## Integration points
This file is the entry point connecting BOLT tool builds to the broader LLVM build tree.

## Risks
Removing a subdirectory silently drops a tool from builds. Changing installation defaults can affect package layout.

## Test/build signals
Successful configuration should create build targets for all listed BOLT tools under the configured install bindir.
