# Research: sources/llvm-project/libc/test/integration/src/CMakeLists.txt

## Purpose
Routes the source integration suite into support, pthread, spawn, stdio, stdlib, sys, and threads subdirectories.

## Important APIs and Data Structures
CMake targets/declarations `subdirectory:__support`, `subdirectory:pthread`, `subdirectory:spawn`, `subdirectory:stdio`, `subdirectory:stdlib`, `subdirectory:sys`, `subdirectory:threads`, `subdirectory:ucontext`, `subdirectory:unistd`.

## Control Flow
CMake processes this file declaratively, creating or extending `subdirectory:__support`, `subdirectory:pthread`, `subdirectory:spawn`, `subdirectory:stdio`, `subdirectory:stdlib`, `subdirectory:sys`, `subdirectory:threads`, `subdirectory:ucontext`, `subdirectory:unistd` and adding dependencies/subdirectories so the parent test target can build or run them.

## Dependencies
No textual includes are present; dependencies are expressed by CMake declarations or shared constants.

## Integration Points
This is itself an integration point: parent CMake files include it to register test targets, dependencies, or child directories in the LLVM libc test graph.

## Risks
Incorrect target dependencies or conditional registration can omit coverage or break only selected build configurations.

## Test and Build Signals
Successful CMake configure/generation should expose `subdirectory:__support`, `subdirectory:pthread`, `subdirectory:spawn`, `subdirectory:stdio`, `subdirectory:stdlib`, `subdirectory:sys`, `subdirectory:threads`, `subdirectory:ucontext`, `subdirectory:unistd` without unresolved dependencies.
