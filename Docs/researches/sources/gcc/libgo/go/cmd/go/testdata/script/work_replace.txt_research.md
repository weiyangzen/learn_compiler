# Research: sources/gcc/libgo/go/cmd/go/testdata/script/work_replace.txt

## Purpose
Positive workspace replacement test that establishes go.work-level `replace` directives override or supply module replacements. Within this file, the behavior is expressed as a `cmd/go` script-style fixture with inline virtual files rather than through standalone source files.

## Important APIs/Data Structures
The primary data structure is the script stream itself: harness commands such as `go, stdout` appear before `-- path --` blocks that materialize fixture files in a temporary workspace. Important embedded artifacts include go.work, m/go.mod, m/m.go, dep/go.mod, dep/dep.go, other/go.mod, other/dep.go, other2/go.mod. Module metadata is carried through modules like example.com/m, example.com/dep, example.com/other, with dependency edges or replacements such as example.com/dep v1.0.0, example.com/other v1.0.0, example.com/dep => ./dep, example.com/other => ./other2, example.com/other v1.0.0 => ./other and imports such as example.com/dep, example.com/other.

## Control Flow
The script executes 4 harness commands in order, starting with `go list -m example.com/dep`and ending with `stdout 'example.com/other v1.0.0 => ./other2'`. Embedded sections then supply 9 virtual files, including go.work, m/go.mod, m/m.go, dep/go.mod, dep/dep.go.

## Dependencies
The fixture depends on the script test harness understanding command directives, virtual file delimiters, and shell-like helpers such as copy, move, remove, and comparison operations. Semantically it depends on workspace-aware Go command behavior around modules `example.com/m, example.com/dep, example.com/other` and packages `example.com/dep, example.com/other`.

## Integration Points
This file integrates with the `cmd/go` script runner, workspace mode via `go.work`, and member-module metadata through inline `go.mod` or `go.sum` content. Its assertions are tied to the workspace loader, minimal version selection, replacement handling, checksum/auth logic, or vet/download subcommands that the script invokes.

## Risks
The main maintenance risk is that workspace semantics are sensitive to normalization of `use` and `replace` entries. Because everything is encoded inline, even a small change to workspace formatting, selected-version text, or output phrasing can invalidate the fixture.

## Test/Build Signals
Explicit checks include stdout 'example.com/dep v1.0.0 => ./dep', stdout 'example.com/other v1.0.0 => ./other2'. The exercised Go entry points are go list -m example.com/dep, go list -m example.com/other.
