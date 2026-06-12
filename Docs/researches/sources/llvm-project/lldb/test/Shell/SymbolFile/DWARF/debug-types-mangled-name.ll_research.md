# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/debug-types-mangled-name.ll

## Purpose
This LLVM IR test verifies LLDB type lookup by mangled/debug identifier rather than by the source-level type name.

## Important APIs/Data Structures
The IR defines `%struct.SameName` and `%struct.DifferentName`. Debug metadata assigns `identifier: "SameName"` to one type and `identifier: "UniqueDifferentName"` to `DifferentName`, whose source name remains `DifferentName`.

## Control Flow
`main` allocates locals of both struct types and returns `0`. The test compiles the IR with `llc`, then runs `lldb-test symbols` with `--mangled-name=UniqueDifferentName`.

## Dependencies
It requires `aarch64`, `llc`, LLDB's symbol test tool, and FileCheck. The IR uses DWARF v5 debug metadata and an arm64 target triple.

## Integration Points
It integrates LLVM debug identifiers, generated DWARF type metadata, and LLDB's type search path for mangled names/compiler identifiers.

## Risks
The test depends on the distinction between displayed type name and debug identifier. Changes in Swift runtime language metadata or identifier emission could alter lookup behavior.

## Test and Build Signals
The expected signal is `Found 1 types:` followed by `struct DifferentName { int i; }`, proving lookup by `UniqueDifferentName` returns the differently named type.
