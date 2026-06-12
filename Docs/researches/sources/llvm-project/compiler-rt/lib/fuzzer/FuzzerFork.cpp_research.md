# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerFork.cpp

## Purpose
This file implements libFuzzer's experimental `-fork` mode. It schedules fuzzing subprocesses, collects their logs and feature files, crash-resistently merges interesting inputs into the main corpus, and manages stop/time/run limits.

## Important APIs and Data Structures
Important structures are `Stats`, `FuzzJob`, `GlobalEnv`, and `JobQueue`. `GlobalEnv` owns original args, corpus directories, temporary directories, global feature/coverage sets, seed file lists, data-flow settings, counters for ignored failures, and job creation/merge methods. The exported function is `FuzzWithFork`.

## Control Flow
`FuzzWithFork` builds a temporary environment, reduces or keeps seed inputs, starts worker threads, and initially enqueues one job per worker. Each job gets an isolated corpus/features directory, log path, merge control file, selected seed subset, and a command line with fork/run flags removed. Worker threads execute commands and push completed jobs to the merge queue. The main thread parses stats, identifies feature-new candidates, runs `CrashResistantMerge`, copies selected files to the main corpus, handles crashes/timeouts/OOMs according to options, adjusts grouping state, and enqueues more jobs until limits or stop conditions fire.

## Dependencies
It depends on `FuzzerCommand.h`, `FuzzerFork.h`, `FuzzerIO.h`, `FuzzerInternal.h`, `FuzzerMerge.h`, `FuzzerSHA1.h`, `FuzzerTracePC.h`, `FuzzerUtil.h`, plus atomics, chrono, condition variables, streams, queues, mutexes, and threads.

## Integration Points
Driver `-fork`, `-fork_corpus_groups`, `-ignore_timeouts`, `-ignore_ooms`, `-ignore_crashes`, `-collect_data_flow`, `-max_total_time`, and `-runs` settings flow into this mode through `FuzzingOptions`. Merge integration uses feature files from child `-features_dir` outputs and updates `TracePC`-based coverage reporting.

## Risks
This code is concurrent and filesystem-heavy. Races are controlled by queues and by deleting temp directories only after worker joins, but platform cleanup behavior remains sensitive. Command-line reconstruction must remove the right parent-only flags and corpus args. Grouped corpus selection assumes `Files` and `FilesSizes` stay sorted by size. Nonignored child crashes stop all jobs and propagate the last exit code.

## Test and Build Signals
Signals include `INFO: -fork=N` startup, repeated progress lines with coverage/features/corpus/exec rates, correct ignored timeout/OOM/crash counters, merged files appearing in the main corpus, data-flow collection logs when enabled, and temp directory cleanup after workers terminate.
