# Research: sources/gcc/libgo/go/cmd/go/testdata/script/work_use_dot.txt

## Purpose
Path normalization test for `go work use .` and absolute-versus-relative workspace entries. Within this file, the behavior is expressed as a `cmd/go` script-style fixture with inline virtual files rather than through standalone source files.

## Important APIs/Data Structures
The primary data structure is the script stream itself: harness commands such as `cp, cd, go, cmp, mv, grep, !, stderr` appear before `-- path --` blocks that materialize fixture files in a temporary workspace. Important embedded artifacts include go.mod, go.work, go.work.rel, bar/baz/go.mod. Module metadata is carried through modules like example, example/bar/baz, with dependency edges or replacements such as none and imports such as none.

## Control Flow
The script executes 20 harness commands in order, starting with `cp go.work go.work.orig`and ending with `cmp ../../go.work ../../go.work.orig`. Embedded sections then supply 4 virtual files, including go.mod, go.work, go.work.rel, bar/baz/go.mod.

## Dependencies
The fixture depends on the script test harness understanding command directives, virtual file delimiters, and shell-like helpers such as copy, move, remove, and comparison operations. Semantically it depends on workspace-aware Go command behavior around modules `example, example/bar/baz` and packages `none`.

## Integration Points
This file integrates with the `cmd/go` script runner, workspace mode via `go.work`, and member-module metadata through inline `go.mod` or `go.sum` content. Its assertions are tied to the workspace loader, minimal version selection, replacement handling, checksum/auth logic, or vet/download subcommands that the script invokes.

## Risks
The main maintenance risk is that negative assertions depend on exact error wording and can churn with CLI text changes; workspace semantics are sensitive to normalization of `use` and `replace` entries. Because everything is encoded inline, even a small change to workspace formatting, selected-version text, or output phrasing can invalidate the fixture.

## Test/Build Signals
Explicit checks include cmp ../../go.work ../../go.work.rel, cmp ../../go.work ../../go.work.orig, grep -count=1 '^use ' ../../go.work, grep '^use ["]?'$PWD'["]?$' ../../go.work. The exercised Go entry points are go work use ., go work use $PWD, ! go work use $PWD ..
