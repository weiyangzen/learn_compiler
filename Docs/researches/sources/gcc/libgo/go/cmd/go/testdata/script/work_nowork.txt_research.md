# Research: sources/gcc/libgo/go/cmd/go/testdata/script/work_nowork.txt

## Purpose
Negative script that verifies workspace subcommands fail cleanly when no go.work file is present. Within this file, the behavior is expressed as a `cmd/go` script-style fixture with inline virtual files rather than through standalone source files.

## Important APIs/Data Structures
The primary data structure is the script stream itself: harness commands such as `!, stderr` appear before `-- path --` blocks that materialize fixture files in a temporary workspace. Important embedded artifacts include go.mod, README.txt. Module metadata is carried through modules like example, with dependency edges or replacements such as none and imports such as none.

## Control Flow
The script executes 10 harness commands in order, starting with `! go work use`and ending with `stderr '^go: no go\.work file found\n\t\(run ''go work init'' first or specify path using GOWORK environment variable\)$'`. Embedded sections then supply 2 virtual files, including go.mod, README.txt.

## Dependencies
The fixture depends on the script test harness understanding command directives, virtual file delimiters, and shell-like helpers such as copy, move, remove, and comparison operations. Semantically it depends on workspace-aware Go command behavior around modules `example` and packages `none`.

## Integration Points
This file integrates with the `cmd/go` script runner, workspace mode via `go.work`, and member-module metadata through inline `go.mod` or `go.sum` content. Its assertions are tied to the workspace loader, minimal version selection, replacement handling, checksum/auth logic, or vet/download subcommands that the script invokes.

## Risks
The main maintenance risk is that negative assertions depend on exact error wording and can churn with CLI text changes. Because everything is encoded inline, even a small change to workspace formatting, selected-version text, or output phrasing can invalidate the fixture.

## Test/Build Signals
Explicit checks include stderr '^go: no go\.work file found\n\t\(run ''go work init'' first or specify path using GOWORK environment variable\)$'. The exercised Go entry points are ! go work use, ! go work use ., ! go work edit, ! go work edit -go=1.18, ! go work sync.
