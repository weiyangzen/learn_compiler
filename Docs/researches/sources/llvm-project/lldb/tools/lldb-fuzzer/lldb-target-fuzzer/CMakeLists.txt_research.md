# Research: sources/llvm-project/lldb/tools/lldb-fuzzer/lldb-target-fuzzer/CMakeLists.txt

## Purpose
Defines the libFuzzer target and run target for fuzzing `SBTarget` creation from arbitrary file contents.

## Important APIs/Data Structures
Uses `add_llvm_fuzzer(lldb-target-fuzzer EXCLUDE_FROM_ALL ...)`, adds the parent include directory, links `liblldb` and `lldbFuzzerUtils`, creates a target-artifact directory, and defines `fuzz-lldb-target`.

## Control Flow
If the fuzzer target exists, it is linked to LLDB and local utilities. The run target executes it from `fuzzer-artifacts/target-artifacts` with `-artifact_prefix=target-`.

## Dependencies
Depends on LLVM Support, liblldb, local `TempFile`, and fuzzer CMake support.

## Integration Points
Integrates target/object-file loading coverage with the common LLDB fuzzer target set.

## Risks
The harness can drive many object-file parsers through `CreateTarget`, so link/plugin availability determines coverage. Artifact directory creation happens as a pre-build command on the executable target.

## Test/Build Signals
Build signals are `lldb-target-fuzzer` and `fuzz-lldb-target`; runtime signals are crashes or sanitizer reports when arbitrary temp files are passed to target creation.
