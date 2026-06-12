# Research: sources/llvm-project/bolt/test/timers.c

## Purpose
This test checks that BOLT and perf2bolt report timer entries for metadata manager phases when `--time-rewrite` is enabled.

## Important APIs/data structures
The program is a minimal `main`. Embedded `FDATA` and `PREAGG` comments provide profile inputs for rewrite and aggregation modes.

## Control flow
The executable returns zero; the main behavior under test is BOLT's diagnostic timing output.

## Dependencies
It uses `%clang`, `link_fdata`, `llvm-bolt`, `perf2bolt`, `FileCheck`, and profile writing via `-w`.

## Integration points
It targets metadata manager phase timing around section processing, pre-CFG, post-CFG, post-emit, and finalize pre-emit.

## Risks
Timer names are diagnostic API surface; renames or missing instrumentation can break this test even if binary output is valid.

## Test/build signals
`FileCheck` expects relevant metadata timer labels for `llvm-bolt` and a smaller set for `perf2bolt`.
