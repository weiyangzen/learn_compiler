# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConfusableTable/CMakeLists.txt

## Purpose
Defines the small host executable target used to generate clang-tidy confusable-character tables.

## Important APIs/Data Structures
The file sets `LLVM_LINK_COMPONENTS` to `Support`, removes `clang-tablegen-targets` from common dependencies, and calls `add_llvm_executable(clang-tidy-confusable-chars-gen BuildConfusableTable.cpp)`.

## Control Flow
CMake configures a standalone generator executable. The parent misc CMake file wires this executable into a custom command that produces `Confusables.inc`.

## Dependencies
Depends on LLVM CMake macros and LLVM Support for the generator implementation.

## Integration Points
Integrated via `add_subdirectory(ConfusableTable)` in the misc CMake file and the `setup_host_tool` invocation there.

## Risks
If this target name changes, the parent generator setup and custom command must change too. Removing common tablegen dependencies prevents unnecessary dependency coupling for the host tool.

## Test/Build Signals
Build signal is successful creation of `clang-tidy-confusable-chars-gen`. The downstream signal is that `genconfusable` can invoke it to produce the include file.
