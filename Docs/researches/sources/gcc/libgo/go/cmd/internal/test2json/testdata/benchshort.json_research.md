# Research: sources/gcc/libgo/go/cmd/internal/test2json/testdata/benchshort.json

## Purpose
Truncated transcript that ends mid-benchmark prefix to exercise early-EOF handling. The file is a serialized transcript of `go test`-style events used to validate how `cmd/internal/test2json` preserves semantics when converting streamed text into structured actions.

## Important APIs/Data Structures
The core structure is newline-delimited JSON objects with fields such as `Action`, `Test`, and `Output`. This fixture contains 6 physical lines and exercises actions `output`. Named tests or benchmarks include none, while representative output payloads include # This file ends in an early EOF to trigger the Benchmark prefix test,, # which only happens when a benchmark prefix is seen ahead of the \n., # Normally that's due to the benchmark running and the \n coming later,, # but to avoid questions of timing, we just use a file with no \n at all..

## Control Flow
The transcript models a streamed event sequence rather than executable code. It resolves to a final state of `output`, with straight-through event ordering and no package trailer text.

## Dependencies
The file depends on the `test2json` reader honoring JSON-lines boundaries, test-name scoping, and raw output preservation. Its semantics also depend on `go test` conventions for benchmark headers, panic traces, subtest naming, and package summary lines.

## Integration Points
This fixture integrates directly with `cmd/internal/test2json` tests that feed canned transcripts into the parser and compare emitted events or final state. It also mirrors upstream `go test` behavior closely enough that bugs in event framing, benchmark detection, or Unicode handling surface here before affecting real consumers.

## Risks
The main risks are that truncated input handling must not misclassify partial benchmark output as a complete event stream. Because the transcript is pre-rendered, any parser change that rewrites whitespace, buffering, or action timing can invalidate the fixture even if the surrounding package is otherwise stable.

## Test/Build Signals
The strongest signals are the action mix `output=6`, the presence of tests `none`, and the terminal output snippets `BenchmarkFoo, 10000 early EOF`. 
