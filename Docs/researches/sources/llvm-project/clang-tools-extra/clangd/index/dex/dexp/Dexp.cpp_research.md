# Research: sources/llvm-project/clang-tools-extra/clangd/index/dex/dexp/Dexp.cpp

## Purpose
This file implements `dexp`, an experimental command-line and REPL tool for exploring clangd indexes, evaluating fuzzy search quality, dumping symbols, finding references, inspecting relations, and exporting index formats.

## Important APIs/Data Structures
Global options include `IndexLocation`, `ExecCommand`, and `ProjectRoot`. `Command` is the base class that owns per-command LLVM option parsing. Concrete commands are `FuzzyFind`, `Lookup`, `Refs`, `Relations`, and `Export`. Helpers include `reportTime`, `getSymbolIDsFromIndex`, `openIndex`, and `runCommand`.

## Control Flow
`main` parses global options, preserves them while resetting LLVM's parser for REPL commands, validates remote mode, opens a local Dex index or remote client, then either runs `-c` once or enters a `LineEditor` loop. Each REPL request is split on spaces, matched against `CommandInfo`, parsed with LLVM command-line utilities, and executed against the active `SymbolIndex`.

## Dependencies
The tool depends on `Index.h`, `Relation.h`, `Serialization.h`, `remote/Client.h`, LLVM command-line and line editor support, URI parsing through included clangd index headers, and `loadIndex`.

## Integration Points
It exercises the same `SymbolIndex` API used by clangd runtime and remote index clients. The `export` command bridges local index reading with `IndexFileOut` serialization.

## Risks
Command parsing is simple space splitting and does not handle shell-style quoting. Remote mode requires `--project-root` but still depends on remote build support. Name-based lookup uses fuzzy find and exact qualified-name filtering, so ambiguous or missing results depend on index quality and scope logic.

## Test/Build Signals
Build signal is the `dexp` target. Functional smoke tests should cover local index opening, single-command mode, REPL `help`, fuzzy find, ID and name lookup, refs filtering, relation queries, YAML/binary export, and remote-client failure behavior when remote support is unavailable.
