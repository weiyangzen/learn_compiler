# Research: sources/llvm-project/lldb/unittests/Target/CMakeLists.txt

## Purpose
This CMake file defines the `TargetTests` LLDB unit-test target and registers binary input artifacts used by target/module/cache tests.

## Important APIs/Data Structures
The build APIs are `add_lldb_unittest` and `add_unittest_inputs`. The source list includes target tests for ABI, registers, execution context, language, module location callbacks, memory regions, memory, memory tags, module cache, path mapping, register flags, remote-aware platform behavior, scratch type systems, stack frame recognizers, summaries, and file finding. Test inputs include Android module binaries/symbols and `TestModule.so`.

## Control Flow
CMake evaluates the file to compile the listed unit-test sources, link LLDB target/platform/object/symbol plugins, and copy registered test inputs. There is no runtime control flow in the CMake file itself.

## Dependencies
It depends on LLDB's CMake test infrastructure, LLVM `Support`, and LLDB libraries/plugins including object-file Breakpad/ELF, Linux/macOS/Android platforms, Breakpad/Symtab symbol files, target, symbol, utility, and testing support.

## Integration Points
This file is the build integration point for all listed target unit tests. Its input registration supports `LocateModuleCallbackTest` and `ModuleCacheTest`.

## Risks
Omitting source files silently removes tests. Missing plugin links can cause test setup failures, while missing inputs lead to runtime file-not-found errors.

## Test/Build Signals
Signals are successful CMake generation, test executable linking, input copying, and runtime execution of `TargetTests`.
