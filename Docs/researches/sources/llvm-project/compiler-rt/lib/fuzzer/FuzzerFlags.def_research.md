# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerFlags.def

## Purpose
This file defines libFuzzer's runtime flag inventory in macro form. It is included by the driver to generate storage, metadata, parsing, defaults, and help text for integer, unsigned, string, and deprecated flags.

## Important APIs and Data Structures
The records use `FUZZER_FLAG_INT`, `FUZZER_FLAG_UNSIGNED`, `FUZZER_FLAG_STRING`, and `FUZZER_DEPRECATED_FLAG`. The flag set covers corpus length/control, seeds, crossover, mutation depth, timeouts, fork/merge modes, crash minimization/cleansing, coverage/value-profile options, workers/jobs, dictionaries, artifact paths, signal handling, memory limits, focus/data-flow tracing, entropic scheduling, and directory creation.

## Control Flow
There is no standalone execution. `FuzzerDriver.cpp` includes this file with different macro definitions to create the `Flags` struct and `FlagDescriptions` array. Runtime parsing then sets fields from strict `-flag=value` arguments and falls back to the defaults declared here.

## Dependencies
The file depends on includers defining the macros before inclusion. Flag semantics depend on the corresponding implementation in driver, fuzzer loop, mutation dispatcher, trace-PC, fork, merge, data-flow, sanitizer signal, and I/O code.

## Integration Points
This is the primary contract between libFuzzer's command-line surface and implementation. Adding a flag here exposes it in `-help=1` unless its description starts with `internal flag`, and the driver maps many of these values into `FuzzingOptions`.

## Risks
Flags without implementation mapping become dead UI, while implementation-only fields without flag records become inaccessible. Defaults materially affect fuzzing behavior, especially `entropic`, `detect_leaks`, `rss_limit_mb`, `ignore_*` in fork mode, and signal handlers. Deprecated or internal flags must remain parseable for compatibility.

## Test and Build Signals
Signals include generated help text listing public flags, parsing of `-flag=value`, warnings for `--flag` spelling, defaults matching expected fuzzer behavior, and mode tests for fork, merge, crash minimization, data-flow, entropic scheduling, and directory creation.
