# Research: sources/llvm-project/lldb/tools/lldb-fuzzer/lldb-commandinterpreter-fuzzer/CMakeLists.txt

## Purpose
Defines the libFuzzer target and run target for fuzzing LLDB's command interpreter.

## Important APIs/Data Structures
Key CMake APIs are `add_llvm_fuzzer(lldb-commandinterpreter-fuzzer EXCLUDE_FROM_ALL ...)`, `target_include_directories`, `target_link_libraries(... liblldb)`, a pre-build artifact directory command, and `add_custom_target(fuzz-lldb-commandinterpreter ...)` with dictionary and ASCII options.

## Control Flow
If the fuzzer target exists, CMake adds include paths, links liblldb, creates an artifact directory before build, and defines a terminal custom target that runs the fuzzer from that directory with `inputdictionary.txt` and `-artifact_prefix=commandinterpreter-`.

## Dependencies
Depends on LLVM Support, libFuzzer CMake support, liblldb, and the local C++ harness plus dictionary file.

## Integration Points
Integrates with the top-level fuzzer directory and provides a named fuzzing entry point for command-interpreter coverage.

## Risks
The run target assumes libFuzzer flags and an ASCII input mode. Linkage against full liblldb can make startup cost and global state management significant.

## Test/Build Signals
Build signals are the `lldb-commandinterpreter-fuzzer` executable and `fuzz-lldb-commandinterpreter` custom target. Runtime artifacts appear under `fuzzer-artifacts/commandinterpreter-artifacts`.
