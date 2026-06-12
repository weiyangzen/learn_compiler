# Research: sources/llvm-project/libsycl/tools/CMakeLists.txt

## Purpose
This CMake file registers libsycl command-line tools by adding the `sycl-ls` subdirectory.

## Important APIs/Data Structures
The only command is `add_subdirectory(sycl-ls)`.

## Control Flow
During configuration, CMake descends into the `sycl-ls` tool directory and processes its executable build rules.

## Dependencies
It depends on `tools/sycl-ls/CMakeLists.txt` existing and being valid in the surrounding libsycl build.

## Integration Points
This file connects `sycl-ls` to the libsycl build, and lit configuration later expects that tool to exist for device discovery.

## Risks
Because all tooling is delegated to a single subdirectory, additional tools must be added explicitly here. A failure in `sycl-ls` configuration can affect test setup.

## Test/Build Signals
Configuring libsycl tools should create a `sycl-ls` target. `lit.cfg.py` provides downstream validation by requiring the executable.
