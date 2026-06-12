# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerLoop.cpp

## Purpose
Implements libFuzzer's main execution loop, target callback execution, feature collection, corpus growth/reduction, crash/timeout/OOM handling, leak detection, and mutation iteration.

## Important APIs and Data Structures
Defines the process-global `Fuzzer *F`, `RunningUserCallback`, `MallocFreeTracer`, malloc/free hooks, and most `Fuzzer` methods. Key methods are `ExecuteCallback`, `RunOne`, `MutateAndTestOne`, `ReadAndExecuteSeedCorpora`, `Loop`, `ReportNewCoverage`, `TryDetectingAMemoryLeak`, `DumpCurrentUnit`, and static crash/alarm/exit callbacks.

## Control Flow
Construction installs sanitizer death and malloc hooks, resets coverage maps, configures tracing, and allocates current-unit storage. `Loop` initializes data-flow and focus settings, executes seed corpus inputs, then repeatedly reloads corpus, expands mutation length, mutates a selected corpus unit, runs the callback, collects features from `TracePC`, and adds or reduces corpus entries. `ExecuteCallback` copies inputs to heap memory, resets trace maps, runs the user callback under MSan controls, checks target rejection, and detects const-input overwrites.

## Dependencies
Uses listed files `FuzzerInternal.h`, `FuzzerMutate.h`, `FuzzerRandom.h`, `FuzzerTracePC.h`, `FuzzerSHA1.h`, and `FuzzerOptions.h`, plus corpus, IO, dataflow, and sanitizer extension infrastructure.

## Integration Points
`LLVMFuzzerMutate` delegates to the active mutation dispatcher. Platform utilities call static callbacks. Merge, fork, corpus, feature-dir, and mutation-graph behavior all depend on this loop.

## Risks
Global singleton state, async signal callbacks, and sanitizer hooks create ordering hazards. Leak detection can be expensive and self-disables after many suspected leaks. Input overwrite detection samples ends of large inputs, so it is not exhaustive.

## Test and Build Signals
Signals include libFuzzer unit tests for corpus growth/reduction, artifact emission, timeout/OOM exit codes, `-max_len`, `-runs`, `-reload`, and custom mutator integration.
