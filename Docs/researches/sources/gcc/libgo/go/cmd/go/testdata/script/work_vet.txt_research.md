# Research: sources/gcc/libgo/go/cmd/go/testdata/script/work_vet.txt

## Purpose
Workspace-mode vet test that ensures `go vet` reports diagnostics for a workspace member package. Within this file, the behavior is expressed as a `cmd/go` script-style fixture with inline virtual files rather than through standalone source files.

## Important APIs/Data Structures
The primary data structure is the script stream itself: harness commands such as `!, stderr` appear before `-- path --` blocks that materialize fixture files in a temporary workspace. Important embedded artifacts include go.work, a/go.mod, a/a.go. Module metadata is carried through modules like example.com/a, with dependency edges or replacements such as none and imports such as fmt.

## Control Flow
The script executes 2 harness commands in order, starting with `! go vet ./a`and ending with `stderr 'fmt.Println call has possible formatting directive'`. Embedded sections then supply 3 virtual files, including go.work, a/go.mod, a/a.go.

## Dependencies
The fixture depends on the script test harness understanding command directives, virtual file delimiters, and shell-like helpers such as copy, move, remove, and comparison operations. Semantically it depends on workspace-aware Go command behavior around modules `example.com/a` and packages `fmt`.

## Integration Points
This file integrates with the `cmd/go` script runner, workspace mode via `go.work`, and member-module metadata through inline `go.mod` or `go.sum` content. Its assertions are tied to the workspace loader, minimal version selection, replacement handling, checksum/auth logic, or vet/download subcommands that the script invokes.

## Risks
The main maintenance risk is that negative assertions depend on exact error wording and can churn with CLI text changes; workspace semantics are sensitive to normalization of `use` and `replace` entries. Because everything is encoded inline, even a small change to workspace formatting, selected-version text, or output phrasing can invalidate the fixture.

## Test/Build Signals
Explicit checks include stderr 'fmt.Println call has possible formatting directive'. The exercised Go entry points are ! go vet ./a.
