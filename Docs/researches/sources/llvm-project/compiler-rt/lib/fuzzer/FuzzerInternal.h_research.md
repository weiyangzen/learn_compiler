# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerInternal.h

## Purpose
Declares the central `fuzzer::Fuzzer` class and internal RAII helpers used by the libFuzzer engine. It connects the target callback, input corpus, mutation dispatcher, options, tracing, leak handling, and crash/signal callbacks.

## Important APIs and Data Structures
`Fuzzer` exposes `Loop`, `ReadAndExecuteSeedCorpora`, `RunOne`, `ExecuteCallback`, merge entrypoints, corpus reread, crash minimization, RSS handling, current-unit access, and static signal callbacks. Internal state tracks current input buffer, SHA1 of the base unit, run counters, leak tracer state, timing, maximum lengths, and temporary unique features.

## Control Flow
The class is constructed with a user callback, corpus, mutation dispatcher, and immutable option snapshot. Public static callbacks delegate to the single process-global `Fuzzer` instance implemented in `FuzzerLoop.cpp`.

## Dependencies
Depends on listed headers `FuzzerInterface.h`, `FuzzerOptions.h`, `FuzzerSHA1.h`, and `FuzzerValueBitMap.h`, plus unlisted internal corpus, mutation, dataflow, and extension-function types.

## Integration Points
`FuzzerLoop.cpp`, `FuzzerMerge.cpp`, platform utility signal handlers, and `LLVMFuzzerMutate` all depend on this class. `ScopedEnableMsanInterceptorChecks` and `ScopedDisableMsanInterceptorChecks` integrate with sanitizer extension functions.

## Risks
The implementation assumes one `Fuzzer` per process and stores current-unit state globally for crash reporting. Thread-local `IsMyThread` is critical for timeout behavior on platforms where alarms arrive in the fuzzing thread.

## Test and Build Signals
Build failures expose missing cross-header declarations. Runtime tests should exercise timeout, crash, leak, merge, and current-unit artifact paths.
