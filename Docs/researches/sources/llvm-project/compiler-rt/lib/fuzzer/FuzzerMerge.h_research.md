# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerMerge.h

## Purpose
Declares the corpus merge model and public crash-resistant merge entrypoint. The header also documents the control-file protocol used between outer and inner merge processes.

## Important APIs and Data Structures
`MergeFileInfo` stores file name, size, features, and coverage IDs. `Merger` stores all files, initial corpus count, first unprocessed file, and last failure. It declares parsing, greedy merge, set-cover merge, memory accounting, and feature aggregation methods. `CrashResistantMerge` is the outer-process orchestration API.

## Control Flow
The documented protocol starts with file counts and names, then appends `STARTED`, `FT`, and `COV` markers during inner-process execution. Merge selection occurs after the control file records all processed inputs.

## Dependencies
Depends on `FuzzerDefs.h`, `FuzzerIO.h`, and standard stream/set/vector types. Implementations live in `FuzzerMerge.cpp`.

## Integration Points
Used by the fuzzer driver and `Fuzzer` class to merge `Corpora[1:]` into `Corpora[0]` based on feature novelty.

## Risks
The header's contract assumes feature IDs are comparable across processes and instrumentation is stable. Callers must pass old/new corpus lists in the expected order or the first-corpus boundary is wrong.

## Test and Build Signals
Compile checks ensure merge declarations match implementation. Unit tests should validate parser behavior and selection semantics independently of target execution.
