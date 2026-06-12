# Research: sources/llvm-project/bolt/test/X86/callcont-fallthru.s

## Purpose
This test checks how pre-aggregated perf traces assign fallthrough counts to call continuations, including ordinary continuations, secondary entry points, landing pads, external origins, and return traces.

## Important APIs/Data Structures
Important symbols are `foo`, `main`, `puts@PLT`, and labels `Ltmp0` through `Ltmp4`. The file embeds multiple `PREAGG-*` trace records and `FileCheck` prefixes for attach, skip, and imputation cases.

## Control Flow
`main` calls `puts@PLT`, tests an argument-derived value, calls `foo`, loops through `Ltmp3`/`Ltmp2`, and has an exception table that makes `Ltmp3` a landing-pad-like continuation.

## Dependencies
It depends on `%clang`, `%clangxx`, shared-object linking, `link_fdata`, `llvm-strip`, `llvm-objcopy`, `llvm-bolt`, `perf2bolt`, and `FileCheck`.

## Integration Points
The test integrates pre-aggregated profile parsing with BOLT CFG printing and perf2bolt fallthrough imputation.

## Risks
External traces may be wrongly attached to landing pads, return traces may be dropped, or PLT fallthroughs may be reported as invalid zero-sized traces.

## Test/Build Signals
Expected signals are `count: 2`, `count: 1`, or `count: 0` under the appropriate prefixes and an imputed fdata entry for `main` with count `3`.

