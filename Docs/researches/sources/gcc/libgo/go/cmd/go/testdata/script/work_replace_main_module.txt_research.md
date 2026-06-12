# Research: sources/gcc/libgo/go/cmd/go/testdata/script/work_replace_main_module.txt

## Purpose
Regression test that ignores replacements of workspace main modules inside member modules and rejects replacing a workspace member at all versions in go.work. Within this file, the behavior is expressed as a `cmd/go` script-style fixture with inline virtual files rather than through standalone source files.

## Important APIs/Data Structures
The primary data structure is the script stream itself: harness commands such as `go, cp, !, stderr` appear before `-- path --` blocks that materialize fixture files in a temporary workspace. Important embedded artifacts include replace_main_module.go.work, go.work, mainmoda/go.mod, dep/go.mod, dep/dep.go, mainmodb/go.mod, mainmodareplacement/go.mod. Module metadata is carried through modules like example.com/mainmoda, example.com/dep, example.com/mainmodb, with dependency edges or replacements such as example.com/dep v1.0.0, example.com/mainmoda => ../mainmodareplacement, example.com/dep => ../dep and imports such as none.

## Control Flow
The script executes 4 harness commands in order, starting with `go list example.com/dep`and ending with `stderr 'go: workspace module example.com/mainmoda is replaced at all versions in the go.work file. To fix, remove the replacement from the go.work file or specify the version at which to replace the module.'`. Embedded sections then supply 7 virtual files, including replace_main_module.go.work, go.work, mainmoda/go.mod, dep/go.mod, dep/dep.go.

## Dependencies
The fixture depends on the script test harness understanding command directives, virtual file delimiters, and shell-like helpers such as copy, move, remove, and comparison operations. Semantically it depends on workspace-aware Go command behavior around modules `example.com/mainmoda, example.com/dep, example.com/mainmodb` and packages `none`.

## Integration Points
This file integrates with the `cmd/go` script runner, workspace mode via `go.work`, and member-module metadata through inline `go.mod` or `go.sum` content. Its assertions are tied to the workspace loader, minimal version selection, replacement handling, checksum/auth logic, or vet/download subcommands that the script invokes.

## Risks
The main maintenance risk is that negative assertions depend on exact error wording and can churn with CLI text changes; workspace semantics are sensitive to normalization of `use` and `replace` entries. Because everything is encoded inline, even a small change to workspace formatting, selected-version text, or output phrasing can invalidate the fixture.

## Test/Build Signals
Explicit checks include stderr 'go: workspace module example.com/mainmoda is replaced at all versions in the go.work file. To fix, remove the replacement from the go.work file or specify the version at which to replace the module.'. The exercised Go entry points are go list example.com/dep, ! go list example.com/dep.
