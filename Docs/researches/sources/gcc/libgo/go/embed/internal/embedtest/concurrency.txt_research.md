# Research: sources/gcc/libgo/go/embed/internal/embedtest/concurrency.txt

## Purpose
This text fixture provides a small, human-readable payload for embed tests. Its content, "Concurrency is not parallelism.", is distinctive enough to prove correct file selection and embedding without requiring large assets.

## Important APIs/Data Structures
The data structure is a single short line of plain text. There are no APIs in the file itself; embed tests typically expose it through `//go:embed` variables as `string`, `[]byte`, or `embed.FS` content.

## Control Flow
The file has no internal flow. Consumer tests either embed it at build time or read it via an embedded filesystem and compare the returned bytes to the expected sentence.

## Dependencies
It depends on the embed test harness referencing this exact path. There are no compile-time dependencies beyond Go's embed machinery in surrounding package code.

## Integration Points
The file integrates with `embed/internal/embedtest`, where different file names and directory patterns are used to verify visibility, globbing, and content retrieval semantics. Its short content is also suitable for exact string assertions in unit tests.

## Risks
Changing punctuation, case, or trailing newline can break tests that assert exact contents. Because the text is meaningful English, editors may be tempted to "fix" it even though it is a golden fixture.

## Test/Build Signals
Its placement under `embed/internal/embedtest` is an explicit test signal. The concise, memorable sentence is typical of a fixture meant for exact embed-content comparisons rather than performance or parser stress.
