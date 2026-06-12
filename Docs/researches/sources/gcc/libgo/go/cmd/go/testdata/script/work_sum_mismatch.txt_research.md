# Research: sources/gcc/libgo/go/cmd/go/testdata/script/work_sum_mismatch.txt

## Purpose
Security test that surfaces a checksum mismatch from one workspace member even when another member has the correct sum. Within this file, the behavior is expressed as a `cmd/go` script-style fixture with inline virtual files rather than through standalone source files.

## Important APIs/Data Structures
The primary data structure is the script stream itself: harness commands such as `!, cmpenv` appear before `-- path --` blocks that materialize fixture files in a temporary workspace. Important embedded artifacts include want-error, go.work, a/go.mod, a/go.sum, a/main.go, b/go.mod, b/go.sum, b/main.go. Module metadata is carried through modules like example.com/hi, with dependency edges or replacements such as "rsc.io/quote" v1.5.2 and imports such as none.

## Control Flow
The script executes 2 harness commands in order, starting with `! go run ./a`and ending with `cmpenv stderr want-error`. Embedded sections then supply 8 virtual files, including want-error, go.work, a/go.mod, a/go.sum, a/main.go.

## Dependencies
The fixture depends on the script test harness understanding command directives, virtual file delimiters, and shell-like helpers such as copy, move, remove, and comparison operations. Semantically it depends on workspace-aware Go command behavior around modules `example.com/hi` and packages `none`.

## Integration Points
This file integrates with the `cmd/go` script runner, workspace mode via `go.work`, and member-module metadata through inline `go.mod` or `go.sum` content. Its assertions are tied to the workspace loader, minimal version selection, replacement handling, checksum/auth logic, or vet/download subcommands that the script invokes.

## Risks
The main maintenance risk is that negative assertions depend on exact error wording and can churn with CLI text changes; workspace semantics are sensitive to normalization of `use` and `replace` entries; checksum fixtures are brittle to upstream module content or auth-policy changes; golden file comparisons will fail on formatting changes even when behavior is equivalent. Because everything is encoded inline, even a small change to workspace formatting, selected-version text, or output phrasing can invalidate the fixture.

## Test/Build Signals
Explicit checks include cmpenv stderr want-error. The exercised Go entry points are ! go run ./a.
