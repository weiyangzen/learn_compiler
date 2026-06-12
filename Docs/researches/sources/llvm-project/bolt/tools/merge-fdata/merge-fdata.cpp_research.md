# Research: sources/llvm-project/bolt/tools/merge-fdata/merge-fdata.cpp

## Purpose
This utility merges multiple BOLT profile files, supporting both legacy fdata text format and YAML binary profile format.

## Important APIs/data structures
Key data structures include `BinaryProfileHeader`, `BinaryFunctionProfile`, `BinaryBasicBlockProfile`, `CallSiteInfo`, `SuccessorInfo`, legacy `CounterTy` and `ProfileTy`, `StringMap`, `ThreadPool`, and command-line options for input files, printing, quiet output, and `-o`.

## Control flow
`main` expands file and directory inputs, detects YAML from the first input, and either calls `mergeLegacyProfiles` or merges YAML headers/functions. Legacy merging parses profiles in parallel per input, validates mode headers, aggregates branch and memory counters, and prints merged text. YAML merging validates profile version and function identity, merges headers, blocks, call sites, and successors, emits sorted YAML unless suppressed, and optionally prints function rankings.

## Dependencies
It depends on BOLT YAML profile mapping, LLVM command-line parsing, filesystem iteration, thread pools, managed statics, and support streams.

## Integration points
The tool provides a profile pre-processing step used by BOLT instrumentation and aggregation workflows.

## Risks
Mixing YAML and legacy files, mixing profile modes, mismatched function hashes, mismatched block instruction counts, or incompatible branch/basic profile flags are hard errors. Legacy parsing tolerates malformed line field counts by warning and skipping.

## Test/build signals
Success prints counts such as files merged or unique objects merged. `--print=exec` or `--print=branches` emits ranking data to stderr.
