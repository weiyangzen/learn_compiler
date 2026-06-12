# Research: sources/llvm-project/lldb/source/Plugins/Highlighter/TreeSitter/Rust/tree-sitter-rust/tree-sitter.json

## Purpose
This file provides Tree-sitter metadata for the vendored Rust grammar.

## Important APIs/data structures
The JSON declares one grammar named `rust`, camelcase `Rust`, scope `source.rust`, path `.`, file type `rs`, highlight/injection/tag query paths, and injection regex `rust`. Metadata records version `0.24.0`, MIT license, description, authors, and repository link. Bindings are enabled for C, Go, Node, Python, Rust, and Swift.

## Control flow
There is no runtime control flow. Tree-sitter tooling reads this metadata to understand grammar identity, query files, and binding support.

## Dependencies
This file assumes the referenced query files exist under `queries/` and that the grammar source lives at the same directory path. LLDB's CMake path directly reads `highlights.scm`, while Tree-sitter tooling can use this JSON for broader metadata.

## Integration points
The metadata aligns the generated parser with Rust source files and highlights. It documents the upstream grammar identity used by LLDB's `tree-sitter-rust` target.

## Risks
Metadata drift from the actual vendored grammar or query files can confuse tooling. LLDB's CMake helper does not appear to consume this JSON directly, so build success does not guarantee metadata correctness.

## Test/build signals
Validation should parse the JSON and verify referenced query files exist. Build signals are indirect through successful grammar generation and highlight-query configuration.
