# Research: sources/llvm-project/lldb/tools/lldb-fuzzer/utils/CMakeLists.txt

## Purpose
Builds a small utility library shared by LLDB fuzzer harnesses.

## Important APIs/Data Structures
Defines `add_lldb_library(lldbFuzzerUtils TempFile.cpp LINK_COMPONENTS Support)`.

## Control Flow
CMake compiles `TempFile.cpp` into `lldbFuzzerUtils`, making it linkable by fuzzer targets that need temp file creation/removal helpers.

## Dependencies
Depends on LLVM Support and the local `TempFile` implementation/header.

## Integration Points
Integrates shared fuzzer helper code into target and DWARF expression fuzzer builds.

## Risks
Only `TempFile.cpp` is included; header-only utilities like `SBDebuggerContextManager.h` are consumed through include paths instead. Missing Support linkage breaks filesystem/raw stream use.

## Test/Build Signals
Build signal is the `lldbFuzzerUtils` library target and successful links from fuzzer executables that depend on it.
