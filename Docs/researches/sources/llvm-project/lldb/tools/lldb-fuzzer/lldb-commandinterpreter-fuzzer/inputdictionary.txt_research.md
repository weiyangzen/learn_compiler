# Research: sources/llvm-project/lldb/tools/lldb-fuzzer/lldb-commandinterpreter-fuzzer/inputdictionary.txt

## Purpose
Seeds the command-interpreter fuzzer with LLDB command keywords likely to reach useful parser paths.

## Important APIs/Data Structures
The data structure is a libFuzzer dictionary with entries `kw1` through `kw4`, mapping to `breakpoint set`, `target`, `run`, and `frame info`.

## Control Flow
The fuzzer run target passes this file through `-dict=...`, causing libFuzzer mutations to incorporate these tokens while generating command strings.

## Dependencies
Depends on libFuzzer dictionary syntax and the command-interpreter fuzzer CMake file.

## Integration Points
Integrates with `fuzz-lldb-commandinterpreter`; it does not affect compilation, only corpus mutation quality.

## Risks
The dictionary is sparse, so it may under-seed many LLDB command families. Syntax errors here would affect fuzzer startup rather than normal builds.

## Test/Build Signals
Runtime signal is libFuzzer accepting the dictionary when `fuzz-lldb-commandinterpreter` starts. Coverage changes are observed through fuzzing metrics/artifacts.
