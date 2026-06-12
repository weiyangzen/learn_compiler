# Research: sources/gcc/libgo/go/cmd/go/testdata/script/work_use_deleted.txt

## Purpose
Cleanup test that ensures recursive `go work use` removes stale paths and collapses to surviving modules after deletions. Within this file, the behavior is expressed as a `cmd/go` script-style fixture with inline virtual files rather than through standalone source files.

## Important APIs/Data Structures
The primary data structure is the script stream itself: harness commands such as `go, cmp` appear before `-- path --` blocks that materialize fixture files in a temporary workspace. Important embedded artifacts include go.work, go.work.want, sub/README.txt, sub/dir/go.mod. Module metadata is carried through modules like example/sub/dir, with dependency edges or replacements such as none and imports such as none.

## Control Flow
The script executes 2 harness commands in order, starting with `go work use -r .`and ending with `cmp go.work go.work.want`. Embedded sections then supply 4 virtual files, including go.work, go.work.want, sub/README.txt, sub/dir/go.mod.

## Dependencies
The fixture depends on the script test harness understanding command directives, virtual file delimiters, and shell-like helpers such as copy, move, remove, and comparison operations. Semantically it depends on workspace-aware Go command behavior around modules `example/sub/dir` and packages `none`.

## Integration Points
This file integrates with the `cmd/go` script runner, workspace mode via `go.work`, and member-module metadata through inline `go.mod` or `go.sum` content. Its assertions are tied to the workspace loader, minimal version selection, replacement handling, checksum/auth logic, or vet/download subcommands that the script invokes.

## Risks
The main maintenance risk is that workspace semantics are sensitive to normalization of `use` and `replace` entries; golden file comparisons will fail on formatting changes even when behavior is equivalent. Because everything is encoded inline, even a small change to workspace formatting, selected-version text, or output phrasing can invalidate the fixture.

## Test/Build Signals
Explicit checks include cmp go.work go.work.want. The exercised Go entry points are go work use -r .. Golden fixture files capture the expected rewritten `go.mod`, `go.work`, or sum-file state.
