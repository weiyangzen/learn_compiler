# Research: sources/gcc/libgo/go/cmd/go/testdata/script/work_replace_conflict_override.txt

## Purpose
Override test that confirms a go.work `replace` directive resolves conflicting per-module replacements. Within this file, the behavior is expressed as a `cmd/go` script-style fixture with inline virtual files rather than through standalone source files.

## Important APIs/Data Structures
The primary data structure is the script stream itself: harness commands such as `go, stdout` appear before `-- path --` blocks that materialize fixture files in a temporary workspace. Important embedded artifacts include go.work, m/go.mod, m/m.go, n/go.mod, n/n.go, dep1/go.mod, dep1/dep.go, dep2/go.mod. Module metadata is carried through modules like example.com/m, example.com/n, example.com/dep, with dependency edges or replacements such as example.com/dep v1.0.0, example.com/dep => ./dep3, example.com/dep => ./dep1, example.com/dep => ./dep2 and imports such as example.com/dep.

## Control Flow
The script executes 2 harness commands in order, starting with `go list -m example.com/dep`and ending with `stdout 'example.com/dep v1.0.0 => ./dep3'`. Embedded sections then supply 11 virtual files, including go.work, m/go.mod, m/m.go, n/go.mod, n/n.go.

## Dependencies
The fixture depends on the script test harness understanding command directives, virtual file delimiters, and shell-like helpers such as copy, move, remove, and comparison operations. Semantically it depends on workspace-aware Go command behavior around modules `example.com/m, example.com/n, example.com/dep` and packages `example.com/dep`.

## Integration Points
This file integrates with the `cmd/go` script runner, workspace mode via `go.work`, and member-module metadata through inline `go.mod` or `go.sum` content. Its assertions are tied to the workspace loader, minimal version selection, replacement handling, checksum/auth logic, or vet/download subcommands that the script invokes.

## Risks
The main maintenance risk is that workspace semantics are sensitive to normalization of `use` and `replace` entries. Because everything is encoded inline, even a small change to workspace formatting, selected-version text, or output phrasing can invalidate the fixture.

## Test/Build Signals
Explicit checks include stdout 'example.com/dep v1.0.0 => ./dep3'. The exercised Go entry points are go list -m example.com/dep.
