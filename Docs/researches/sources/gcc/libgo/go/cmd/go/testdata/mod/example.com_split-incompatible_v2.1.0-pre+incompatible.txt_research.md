# Research: sources/gcc/libgo/go/cmd/go/testdata/mod/example.com_split-incompatible_v2.1.0-pre+incompatible.txt

## Purpose
This file is a synthetic module-proxy fixture for `cmd/go` tests. It models the `incompatible major-version handling` scenario for `example.com/split-incompatible` at `v2.1.0-pre+incompatible`, allowing module-loading tests to exercise deterministic version metadata and file contents without contacting an external proxy or VCS. The free-text preamble states: "Written by hand. Test case for getting a package that has been moved to a nested module, with a +incompatible version (and thus no go.mod file) at the root module.."

## Important APIs/Data Structures
The fixture uses the sectioned proxy-test format built around `-- name --` delimiters. This instance exposes `.info` version metadata, `.mod` proxy metadata, with section names `.mod`, `.info`, `README.txt`. It carries 1 materialized file section(s), including 0 Go source file(s). Direct module requirements mentioned in visible metadata are none.

## Control Flow
The file itself is passive; control flow comes from the test harness. The harness splits the sectioned text into synthetic proxy artifacts, writes side files such as `.mod` and `.info`, unpacks embedded source files into a temporary module tree, and then lets `cmd/go` perform version selection, package loading, or compilation against that synthesized module state. The arrangement of files in this specific fixture determines whether the scenario succeeds, is retracted, is deprecated, or fails for structural reasons.

## Dependencies
The fixture depends on the `cmd/go` module-proxy test loader understanding its section delimiters and on the surrounding tests resolving the filename to the expected module/version lookup key. Visible dependency edges in the file mention none, and the embedded source layout may also depend on package-path conventions such as nested modules, `package main`, internal-package visibility, or missing packages.

## Integration Points
Its primary integration point is the path under `go/cmd/go/testdata/mod`, where the filename encodes the lookup identity used by the test proxy. Inside the file, `.info`, `.mod`, `go.mod`, and source-file sections integrate with different parts of `cmd/go`: version queries read metadata, MVS and retraction logic read module directives, and package loading or compilation consumes the embedded source tree.

## Risks
These fixtures are intentionally close to edge cases, so small edits can destroy the behavior a regression test is trying to pin down. For this file, the main risks are section-order or delimiter damage, accidental normalization of malformed content, and semantic drift in the scenario markers. The visible content suggests contains `+incompatible` version markers; contains prerelease markers; is intentionally hand-written rather than machine-generated.

## Test/Build Signals
Strong signals come from which sections exist and what kind of source tree they define. This fixture has `has_info=true`, `has_mod=true`, and `has_go_mod=false`; it includes 0 Go source file(s) and 1 total materialized file section(s). The filename and section contents together indicate whether tests should expect normal resolution, version-ordering edge cases, compile errors, retraction/deprecation messages, or proxy-format rejection.
