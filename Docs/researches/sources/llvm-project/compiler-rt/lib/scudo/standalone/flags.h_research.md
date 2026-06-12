# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/flags.h

## Purpose
`flags.h` declares the runtime `Flags` structure and functions for initializing and registering Scudo allocator flags.

## Important APIs/data structures
`Flags` is generated from `flags.inc`, with optional `GWP_ASAN_` fields from `gwp_asan/options.inc`. It declares `setDefaults()`, `getFlags()`, `initFlags()`, and `registerFlags(FlagParser *, Flags *)`.

## Control flow
Consumers call `getFlags()` to inspect parsed configuration after `initFlags()`. `registerFlags` is separated so tests or initialization code can register the same fields into a parser.

## Dependencies
It depends on `internal_defs.h` for basic types and compile attributes. It forward-declares `FlagParser` to avoid pulling parser internals into all flag consumers.

## Integration points
The top-level allocator stores flag values into atomic options and thresholds during `Allocator::init`. Fuzzer and wrapper behavior can change through these flags.

## Risks
Because fields are macro-generated, `flags.inc` is the single source of truth. Any mismatch between flag type and parser type would corrupt option storage. The maximum parser count in `flags_parser.h` must accommodate all registered flags plus optional GWP-ASan flags.

## Test/build signals
Compilation with and without `GWP_ASAN_HOOKS` checks structure generation. Runtime option tests validate that each field is parsed and consumed correctly.
