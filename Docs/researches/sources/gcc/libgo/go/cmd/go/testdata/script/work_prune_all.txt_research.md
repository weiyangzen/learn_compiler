# Research: sources/gcc/libgo/go/cmd/go/testdata/script/work_prune_all.txt

## Purpose
Expanded pruning fixture that checks `go list -m all` includes selected reachable modules and excludes pruned-only transitive nodes. Within this file, the behavior is expressed as a `cmd/go` script-style fixture with inline virtual files rather than through standalone source files.

## Important APIs/Data Structures
The primary data structure is the script stream itself: harness commands such as `go, stdout, !` appear before `-- path --` blocks that materialize fixture files in a temporary workspace. Important embedded artifacts include go.work, a/go.mod, a/foo.go, b/go.mod, b/b.go, p/go.mod, p/main.go, q1_0_0/go.mod. Module metadata is carried through modules like example.com/a, example.com/b, example.com/p, example.com/q, example.com/r, example.com/w, with dependency edges or replacements such as example.com/b v1.0.0, example.com/z v1.0.0, example.com/q v1.1.0, example.com/q v1.0.0, example.com/r v1.0.0, example.com/w v1.0.0 and imports such as example.com/b, example.com/q, fmt, example.com/r, example.com/w, example.com/z.

## Control Flow
The script executes 7 harness commands in order, starting with `go list -m all`and ending with `! stdout 'example.com/y'`. Embedded sections then supply 27 virtual files, including go.work, a/go.mod, a/foo.go, b/go.mod, b/b.go.

## Dependencies
The fixture depends on the script test harness understanding command directives, virtual file delimiters, and shell-like helpers such as copy, move, remove, and comparison operations. Semantically it depends on workspace-aware Go command behavior around modules `example.com/a, example.com/b, example.com/p, example.com/q, example.com/r, example.com/w` and packages `example.com/b, example.com/q, fmt, example.com/r, example.com/w, example.com/z`.

## Integration Points
This file integrates with the `cmd/go` script runner, workspace mode via `go.work`, and member-module metadata through inline `go.mod` or `go.sum` content. Its assertions are tied to the workspace loader, minimal version selection, replacement handling, checksum/auth logic, or vet/download subcommands that the script invokes.

## Risks
The main maintenance risk is that negative assertions depend on exact error wording and can churn with CLI text changes; workspace semantics are sensitive to normalization of `use` and `replace` entries. Because everything is encoded inline, even a small change to workspace formatting, selected-version text, or output phrasing can invalidate the fixture.

## Test/Build Signals
Explicit checks include stdout 'example.com/w v1.0.0', stdout 'example.com/q v1.1.0', stdout 'example.com/z v1.1.0', stdout 'example.com/x v1.0.0'. The exercised Go entry points are go list -m all.
