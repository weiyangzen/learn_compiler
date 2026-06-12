# Research: sources/llvm-project/lldb/source/Plugins/Highlighter/TreeSitter/Swift/tree-sitter-swift/tree-sitter.json

## Purpose
This file provides Tree-sitter metadata for the vendored Swift grammar.

## Important APIs/data structures
The JSON declares one grammar named `swift`, camelcase `Swift`, scope `source.swift`, path `.`, file type `swift`, highlight/injection/local query paths, and injection regex `swift`. Metadata records version `0.7.1`, MIT license, description, author, and repository link. Bindings are enabled for C, Go, Node, Python, Rust, and Swift.

## Control flow
There is no runtime control flow. Tree-sitter tooling reads the JSON as grammar metadata.

## Dependencies
The metadata assumes the referenced query files exist under `queries/`. LLDB's CMake helper directly consumes `highlights.scm`, while this JSON documents the broader grammar configuration for Tree-sitter tooling.

## Integration points
The file identifies the vendored grammar and its expected query files. It aligns the Swift parser with Swift file extensions and source scope.

## Risks
Metadata can drift from actual vendored grammar files without breaking LLDB's build if LLDB does not read this JSON directly. The repository URL uses a `git+https` form that may matter to external tooling but not LLDB CMake.

## Test/build signals
Validation should parse the JSON and verify query paths exist. Build signals are indirect through successful Swift parser generation and highlight-query header configuration.
