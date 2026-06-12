# Research: sources/gcc/libgo/go/cmd/go/testdata/script/work_why_download_graph.txt

## Purpose
Workspace-mode integration test for `go mod download`, `go mod why`, and `go mod graph`. Within this file, the behavior is expressed as a `cmd/go` script-style fixture with inline virtual files rather than through standalone source files.

## Important APIs/Data Structures
The primary data structure is the script stream itself: harness commands such as `go, exists, !, stdout` appear before `-- path --` blocks that materialize fixture files in a temporary workspace. Important embedded artifacts include go.work, a/go.mod, a/main.go, b/go.mod, c/go.mod. Module metadata is carried through modules like example.com/a, example.com/b, example.com/c, with dependency edges or replacements such as "rsc.io/quote" v1.5.2, example.com/c v1.0.0, example.com/c => ../c and imports such as none.

## Control Flow
The script executes 16 harness commands in order, starting with `go mod download rsc.io/quote`and ending with `stdout 'example.com/a rsc.io/quote@v1.5.2\nexample.com/b example.com/c@v1.0.0\nrsc.io/quote@v1.5.2 rsc.io/sampler@v1.3.0\nrsc.io/sampler@v1.3.0 golang.org/x/text@v0.0.0-20170915032832-14c0d48ead0c'`. Embedded sections then supply 5 virtual files, including go.work, a/go.mod, a/main.go, b/go.mod, c/go.mod.

## Dependencies
The fixture depends on the script test harness understanding command directives, virtual file delimiters, and shell-like helpers such as copy, move, remove, and comparison operations. Semantically it depends on workspace-aware Go command behavior around modules `example.com/a, example.com/b, example.com/c` and packages `none`.

## Integration Points
This file integrates with the `cmd/go` script runner, workspace mode via `go.work`, and member-module metadata through inline `go.mod` or `go.sum` content. Its assertions are tied to the workspace loader, minimal version selection, replacement handling, checksum/auth logic, or vet/download subcommands that the script invokes.

## Risks
The main maintenance risk is that negative assertions depend on exact error wording and can churn with CLI text changes; workspace semantics are sensitive to normalization of `use` and `replace` entries. Because everything is encoded inline, even a small change to workspace formatting, selected-version text, or output phrasing can invalidate the fixture.

## Test/Build Signals
Explicit checks include exists $GOPATH/pkg/mod/cache/download/rsc.io/quote/@v/v1.5.2.info, exists $GOPATH/pkg/mod/cache/download/rsc.io/quote/@v/v1.5.2.mod, exists $GOPATH/pkg/mod/cache/download/rsc.io/quote/@v/v1.5.2.zip, stdout '# rsc.io/quote\nexample.com/a\nrsc.io/quote'. The exercised Go entry points are go mod download rsc.io/quote, go mod download, go mod why rsc.io/quote, go mod graph.
