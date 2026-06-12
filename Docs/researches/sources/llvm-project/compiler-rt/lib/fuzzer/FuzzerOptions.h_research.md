# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerOptions.h

## Purpose

`FuzzerOptions.h` defines `fuzzer::FuzzingOptions`, the runtime configuration structure consumed throughout libFuzzer after command-line parsing. It centralizes limits, mutation policy, corpus behavior, reporting, coverage, leak detection, signal handling, and artifact settings.

## Important APIs and Data Structures

- Size/time/resource limits: `MaxLen`, `UnitTimeoutSec`, `MaxTotalTimeSec`, `RssLimitMb`, `MallocLimitMb`, and exit codes.
- Mutation controls: `DoCrossOver`, `CrossOverUniformDist`, `MutateDepth`, `ReduceDepth`, `OnlyASCII`, and entropic scheduling fields.
- Corpus controls: `OutputCorpus`, `ReloadIntervalSec`, `KeepSeed`, `PreferSmall`, `ShuffleAtStartUp`, `ReduceInputs`, and `MaxNumberOfRuns`.
- Reporting and coverage controls: `PrintNEW`, `PrintCoverage`, `PrintFullCoverage`, `PrintCorpusStats`, `PrintFinalStats`, `PrintNewCovPcs`, and `PrintNewCovFuncs`.
- Signal flags: `HandleAbrt`, `HandleAlrm`, `HandleBus`, `HandleFpe`, `HandleIll`, `HandleInt`, `HandleSegv`, `HandleTerm`, `HandleTrap`, `HandleXfsz`, `HandleUsr1`, `HandleUsr2`, and `HandleWinExcept`.

## Control Flow

The driver populates this structure from flags, then passes it into `Fuzzer`, `MutationDispatcher`, signal setup, corpus scheduling, merge, and reporting code. Most fields are read repeatedly during the fuzz loop rather than recomputed.

## Dependencies

The header only depends on `FuzzerDefs.h` and standard string/vector types pulled through that common definitions layer.

## Integration Points

The options object is copied into `Fuzzer`, `MutationDispatcher`, and platform signal handlers. It controls `TracePC` settings, output paths, sanitizer-resource callbacks, data-flow/focus behavior, and artifact generation.

## Risks

Defaults are part of runtime behavior. Changing booleans such as `IgnoreTimeouts`, `DetectLeaks`, `Entropic`, or `DoCrossOver` alters compatibility and fuzzing results. Several fields interact, for example `ReloadIntervalSec` requires `OutputCorpus`, and signal handler flags are platform-specific.

## Test and Build Signals

Signals include command-line flag tests mapping to expected fields, fuzz loop behavior matching limits and exit codes, platform handlers honoring selected `Handle*` flags, and report output appearing only under the requested print options.
