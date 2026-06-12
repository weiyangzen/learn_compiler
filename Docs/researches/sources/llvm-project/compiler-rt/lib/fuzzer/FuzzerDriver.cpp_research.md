# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerDriver.cpp

## Purpose
`FuzzerDriver.cpp` is libFuzzer's main orchestration layer. It parses runtime flags, initializes external hooks and options, chooses operating modes, starts workers or fork mode, handles corpus/dictionary/data-flow setup, and finally enters the main fuzzing loop.

## Important APIs and Data Structures
It defines the global `Flags` object generated from `FuzzerFlags.def`, `FlagDescription`, `FuzzerDriver`, `LLVMFuzzerRunDriver`, and the global `ExternalFunctions *EF`. Important helpers include `ParseFlags`, `RunInMultipleProcesses`, `RunOneTest`, crash minimization/cleansing functions, `Merge`, `AnalyzeDictionary`, `ParseSeedInputs`, and `ReadCorpora`.

## Control Flow
Startup initializes `EF`, calls optional `LLVMFuzzerInitialize`, checks `argv[0]`, parses flags, handles help and descriptor-closing options, and may dispatch to multi-process jobs. It then populates `FuzzingOptions`, validates output/artifact directories, loads dictionaries, initializes RNG, `MutationDispatcher`, `InputCorpus`, and `Fuzzer`, installs signal handlers, and selects special modes in priority order: crash minimization, cleansing, fixed input execution, fork mode, merge, merge inner step, dictionary analysis, or normal `F->Loop`.

## Dependencies
This file depends on most libFuzzer internals: command execution, corpus, fork, I/O, interface, internal fuzzer loop, merge, mutation, platform, random, and trace-PC headers. It also uses C++ threading, atomics, mutexes, chrono, file streams, and C library utilities.

## Integration Points
It is the C/C++ entry point used by `FuzzerMain.cpp`, standalone embedders via `LLVMFuzzerRunDriver`, sanitizer signal handling, sanitizer external functions, fork/merge/data-flow subsystems, dictionary parsing, and corpus directory management. Its flag table is generated from `FuzzerFlags.def`.

## Risks
The driver contains many mode interactions, so flag precedence is a major risk. Directory validation can exit early, `-ignore_remaining_args=1` changes parsing boundaries, and subprocess modes rebuild command lines by removing selected flags. `exit(0)` is used intentionally to avoid destruction paths, so callers should not expect normal stack unwinding after fuzzing.

## Test and Build Signals
Signals include correct `-help=1` output, proper fixed-file execution without fuzzing, successful corpus merge/minimize/cleanse modes, worker logs for `-jobs/-workers`, fork-mode progress, dictionary analysis output, and final stats after normal fuzzing. Build signals include a visible `__libfuzzer_is_present` symbol and exported `LLVMFuzzerRunDriver`.
