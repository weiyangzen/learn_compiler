# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerMerge.cpp

## Purpose
Implements crash-resistant corpus merging. It separates target execution in an inner process from merge selection in an outer process so crashes, leaks, OOMs, and timeouts can be tolerated while preserving progress in a control file.

## Important APIs and Data Structures
Implements `Merger::Parse`, `Merge`, `SetCoverMerge`, `AllFeatures`, `ApproximateMemoryConsumption`, `Fuzzer::CrashResistantMergeInternalStep`, `WriteNewControlFile`, and `CrashResistantMerge`. Control records include file names plus `STARTED`, `FT`, and `COV` lines.

## Control Flow
The outer process parses or creates a control file, launches inner processes with `merge_inner`, and retries until all files are processed. The inner process resumes from `FirstNotProcessedFile`, writes `STARTED`, runs each input, collects features and observed PCs from `TracePC`, then appends `FT` and `COV`. After execution completes, the outer process parses coverage and greedily selects files that add features, or uses a set-cover approximation.

## Dependencies
Uses listed `FuzzerMerge.h`, `FuzzerInternal.h`, `FuzzerTracePC.h`, and `FuzzerUtil.h`, plus command and IO helpers.

## Integration Points
Called from driver merge modes. It executes the same target callback path as normal fuzzing but makes corpus copy decisions outside the crashing process.

## Risks
Control-file corruption or format drift aborts parsing. Feature IDs are sorted for normal merge, while set-cover maps features modulo a fixed feature-set size, creating possible underestimation. Reused known files require stable corpus file identity.

## Test and Build Signals
Useful tests cover interrupted/resumed merges, skipped failing inputs, set-cover output, control file parsing, and platform command execution.
