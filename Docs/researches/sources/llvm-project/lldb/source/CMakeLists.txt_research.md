# Research: sources/llvm-project/lldb/source/CMakeLists.txt

## Purpose
This file is the top-level CMake entry for LLDB source subdirectories. It establishes include paths and orders all source-library subdirectories.

## Important APIs/Data Structures
The relevant CMake APIs are `include_directories` and `add_subdirectory`. It adds current source and binary directories as include roots, then enumerates LLDB subsystem directories from `Breakpoint` through `Version`.

## Control Flow
CMake enters this file from the broader LLDB build, adds local include paths, processes subsystem subdirectories, and deliberately adds `API` last because `liblldb` links against every other target and therefore needs those targets already created.

## Dependencies
It depends on the existence of all listed subdirectories and their own CMake targets. It does not directly link libraries, but it controls creation order for Breakpoint, Commands, Core, DataFormatters, Expression, Host, Initialization, Interpreter, Plugins, Protocol, Symbol, Target, Utility, ValueObject, Version, and API.

## Integration Points
Every LLDB source-library CMake file in this subset is reached through this file. The ordering affects target availability and link graph construction, especially for `API`.

## Risks
Removing or reordering subdirectories can break target dependencies. The global include directories can mask missing local include declarations because many subdirectories inherit these paths. Adding new source subsystems requires updating this list.

## Test/Build Signals
The main signal is successful LLDB CMake configuration and generation. Failures in target creation order or missing subdirectories will appear before compilation. Runtime tests are not tied directly to this file.
