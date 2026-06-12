# Research: sources/gcc/libgo/go/cmd/internal/test2json/testdata/unicode.json

## Purpose
Passing transcript focused on non-ASCII output payloads. The file is a serialized transcript of `go test`-style events used to validate how `cmd/internal/test2json` preserves semantics when converting streamed text into structured actions.

## Important APIs/Data Structures
The core structure is newline-delimited JSON objects with fields such as `Action`, `Test`, and `Output`. This fixture contains 10 physical lines and exercises actions `run, output, pass`. Named tests or benchmarks include TestUnicode, while representative output payloads include === RUN   TestUnicode, Μπορώ να φάω σπασμένα γυαλιά χωρίς να πάθω τίποτα. Μπορώ να φάω σπασμένα γυαλιά χωρίς να πάθω τίποτα., 私はガラスを食べられます。それは私を傷つけません。私はガラスを食べられます。それは私を傷つけません。, --- PASS: TestUnicode.

## Control Flow
The transcript models a streamed event sequence rather than executable code. It resolves to a final state of `pass`, with straight-through event ordering and explicit package-level PASS/FAIL trailers.

## Dependencies
The file depends on the `test2json` reader honoring JSON-lines boundaries, test-name scoping, and raw output preservation. Its semantics also depend on `go test` conventions for benchmark headers, panic traces, subtest naming, and package summary lines.

## Integration Points
This fixture integrates directly with `cmd/internal/test2json` tests that feed canned transcripts into the parser and compare emitted events or final state. It also mirrors upstream `go test` behavior closely enough that bugs in event framing, benchmark detection, or Unicode handling surface here before affecting real consumers.

## Risks
The main risks are that Unicode test names or payloads can expose escaping, splitting, or encoding bugs. Because the transcript is pre-rendered, any parser change that rewrites whitespace, buffering, or action timing can invalidate the fixture even if the surrounding package is otherwise stable.

## Test/Build Signals
The strongest signals are the action mix `run=1, output=7, pass=2`, the presence of tests `TestUnicode`, and the terminal output snippets `אני יכול לאכול זכוכית וזה לא מזיק לי. אני יכול לאכול זכוכית וזה לא מזיק לי., PASS`. The fixture also proves non-ASCII payload handling.
