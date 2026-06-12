# Research: sources/gcc/libgo/go/cmd/go/testdata/script/work_regression_hang.txt

## Purpose
Regression test for a workspace module-loading hang caused by pruning state and a dependency cycle between main-module dependencies. Within this file, the behavior is expressed as a `cmd/go` script-style fixture with inline virtual files rather than through standalone source files.

## Important APIs/Data Structures
The primary data structure is the script stream itself: harness commands such as `go` appear before `-- path --` blocks that materialize fixture files in a temporary workspace. Important embedded artifacts include go.work, a/go.mod, a/foo.go, b/go.mod, b/b.go, b/cmd/main.go, c/go.mod, c/c.go. Module metadata is carried through modules like example.com/a, example.com/b, example.com/c, with dependency edges or replacements such as example.com/b v1.0.0, example.com/c v1.0.0, example.com/b v1.0.0 => ../b, example.com/c v1.0.0 => ../c and imports such as example.com/b, example.com/c.

## Control Flow
The script executes 1 harness commands in order, starting with `go list -m -f '{{.Version}}' example.com/c`. Embedded sections then supply 8 virtual files, including go.work, a/go.mod, a/foo.go, b/go.mod, b/b.go.

## Dependencies
The fixture depends on the script test harness understanding command directives, virtual file delimiters, and shell-like helpers such as copy, move, remove, and comparison operations. Semantically it depends on workspace-aware Go command behavior around modules `example.com/a, example.com/b, example.com/c` and packages `example.com/b, example.com/c`.

## Integration Points
This file integrates with the `cmd/go` script runner, workspace mode via `go.work`, and member-module metadata through inline `go.mod` or `go.sum` content. Its assertions are tied to the workspace loader, minimal version selection, replacement handling, checksum/auth logic, or vet/download subcommands that the script invokes.

## Risks
The main maintenance risk is that workspace semantics are sensitive to normalization of `use` and `replace` entries. Because everything is encoded inline, even a small change to workspace formatting, selected-version text, or output phrasing can invalidate the fixture.

## Test/Build Signals
The exercised Go entry points are go list -m -f '{{.Version}}' example.com/c.
