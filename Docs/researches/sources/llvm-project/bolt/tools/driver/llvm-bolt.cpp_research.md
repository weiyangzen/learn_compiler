# Research: sources/llvm-project/bolt/tools/driver/llvm-bolt.cpp

## Purpose
This is the main BOLT driver source. It dispatches between binary optimization (`llvm-bolt`), profile aggregation (`perf2bolt`), and profile/binary comparison (`llvm-boltdiff`) based on executable name.

## Important APIs/data structures
Important elements include command-line categories, positional input options, `InputDataFilename`, `InputDataFilename2`, `LogFile`, mode flags such as `AggregateOnly` and `DiffOnly`, `RewriteInstance`, `MachORewriteInstance`, `DataAggregator`, and `BoltRevision`.

## Control flow
`main` initializes LLVM diagnostics and all BOLT targets, selects mode from `argv[0]`, validates inputs, optionally redirects journal output to a log file, loads binaries, and then either runs one rewrite instance, a Mach-O rewrite instance, or two ELF rewrite instances followed by comparison.

## Dependencies
It depends on BOLT profile and rewrite libraries, command-line option definitions, LLVM object loading, target initialization, path utilities, and signal handling.

## Integration points
This file is the front door to most BOLT workflows: reading `.fdata`, reading perf data, writing optimized binaries, aggregating profiles, and comparing two profile-guided binary analyses.

## Risks
Mode dispatch is name-based, so symlink names must be stable. Direct perf reading outside aggregate mode is explicitly warned as unsupported. Diff mode only supports ELF pairs.

## Test/build signals
Build success requires all target initializer symbols. Runtime validation checks include required `-o`, required perf data for `perf2bolt`, required `-data` and `-data2` for diff mode, and input file existence.
