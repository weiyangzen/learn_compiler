# Research: sources/llvm-project/bolt/lib/Passes/ProfileQualityStats.cpp

## Purpose

`ProfileQualityStats.cpp` implements a reporting pass that measures profile consistency for the hottest functions. It diagnoses CFG continuity, call-graph flow conservation, CFG flow conservation, and exception-handling profile behavior.

## Important APIs/Data Structures

- `PrintProfileQualityStats::shouldOptimize()` filters empty or invalid-profile functions.
- `PrintProfileQualityStats::runOnFunctions()` gathers eligible functions and triggers reporting.
- `FlowInfo` stores per-function incoming CFG flows, outgoing CFG flows, min/max flow maps, and call-graph incoming flows.
- `printDistribution()` prints percentile-style distributions.
- `computeFlowMappings()` builds all flow maps from CFG branch counts, direct calls, indirect call profiles, external entry counts, and stale-function perf call-site data.

## Control Flow

The pass collects valid profiled functions, sorts them by execution count, and limits reporting to `--top-functions-for-profile-quality-check`. It computes flow maps across all binary functions, then prints aggregate metrics for the hottest selected range. With verbosity enabled, it also splits the selected range into five hotness buckets and repeats the same metrics per bucket.

CFG continuity uses BFS from function entry blocks through positive-count CFG edges and measures unreachable positive-count blocks. Call-graph flow conservation compares function entry net CFG outflow with recorded call-graph inflow. CFG flow conservation compares each internal block's incoming and outgoing/call flow with weighted and worst-gap summaries. Exception-handling stats compare landing-pad execution counts with total block and invoke counts.

## Dependencies

The file depends on `BinaryContext`, `BinaryFunction`, `BinaryBasicBlock`, branch metadata, call annotations, memory-independent profile data structures such as `IndirectCallSiteProfile`, and LLVM support utilities for formatting, queues, maps, and sets.

## Integration Points

This is a diagnostic pass and does not mutate code. It integrates with BOLT's function pass filtering, profile validity checks, call-target symbol resolution through `BC.getFunctionForSymbol()`, and verbosity-controlled dumping of suspicious functions.

## Risks

The percentile index is computed directly from vector size and configured percentile; invalid values near or above 100 can index at the end if not constrained elsewhere. Flow metrics deliberately skip entries, exits, landing pads, recursive-call blocks, invalid profiles, and low-count blocks, so conclusions are diagnostic rather than proof of profile correctness. Stale functions use perf call-site data only for call-graph inflow, not CFG maps.

## Test/Build Signals

Useful signals include profiles with disconnected positive-count CFG regions, indirect-call profiles, external entry counts, recursive calls, landing pads, and invalid/stale profiles. Runtime output begins with `BOLT-INFO: profile quality metrics for the hottest ... functions` and expands distributions when `--verbosity` is at least 1.
