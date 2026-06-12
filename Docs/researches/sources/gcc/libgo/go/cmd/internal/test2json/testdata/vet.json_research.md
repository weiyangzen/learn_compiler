# Research: sources/gcc/libgo/go/cmd/internal/test2json/testdata/vet.json

## Purpose
Large passing transcript for vet-style tests with nested subtests and tagged outputs in plain ASCII. The file is a serialized transcript of `go test`-style events used to validate how `cmd/internal/test2json` preserves semantics when converting streamed text into structured actions.

## Important APIs/Data Structures
The core structure is newline-delimited JSON objects with fields such as `Action`, `Test`, and `Output`. This fixture contains 182 physical lines and exercises actions `run, output, pause, cont, pass`. Named tests or benchmarks include TestVet, TestVetAsm, TestVetDirs, TestTags, TestVetVerbose, TestTags/testtag, TestVet/0, TestVet/1, while representative output payloads include === RUN   TestVet, === PAUSE TestVet, === RUN   TestVetAsm, === PAUSE TestVetAsm.

## Control Flow
The transcript models a streamed event sequence rather than executable code. It resolves to a final state of `pass`, with interleaved pause/continue transitions and explicit package-level PASS/FAIL trailers.

## Dependencies
The file depends on the `test2json` reader honoring JSON-lines boundaries, test-name scoping, and raw output preservation. Its semantics also depend on `go test` conventions for benchmark headers, panic traces, subtest naming, and package summary lines.

## Integration Points
This fixture integrates directly with `cmd/internal/test2json` tests that feed canned transcripts into the parser and compare emitted events or final state. It also mirrors upstream `go test` behavior closely enough that bugs in event framing, benchmark detection, or Unicode handling surface here before affecting real consumers.

## Risks
The main risks are that pause/cont ordering is easy to regress when nested subtests are interleaved. Because the transcript is pre-rendered, any parser change that rewrites whitespace, buffering, or action timing can invalidate the fixture even if the surrounding package is otherwise stable.

## Test/Build Signals
The strongest signals are the action mix `run=21, output=97, pause=21, cont=21, pass=22`, the presence of tests `TestVet, TestVetAsm, TestVetDirs, TestTags, TestVetVerbose, TestTags/testtag`, and the terminal output snippets `PASS, ok  	cmd/vet	(cached)`. 
