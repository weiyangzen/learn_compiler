# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/find-type-in-function.cpp

## Purpose

This currently XFAILed shell test documents desired behavior for type lookup when two different local `struct foo` definitions exist in separate functions. It checks whether `lldb-test symbols --name=foo --find=type` can find function-local type declarations.

## Important APIs/Data Structures

The file defines `struct foo {}` inside `func1()` and another `struct foo {}` inside `func2()`, with `main` calling both functions. The important test APIs are `%clang -g`, `ld.lld`, `lldb-test symbols --find=type`, and FileCheck prefixes for the expected lookup result.

## Control Flow

The build compiles a Linux x86_64 object with debug info, links it with lld, and asks LLDB's symbol test tool to find types named `foo`. The comment states the intended result is either both local structs or the first, but not a hard failure; the `XFAIL: *` marks the behavior as known not to pass everywhere or not implemented.

## Dependencies

It depends on Clang debug info for block/function-local types, lld, `lldb-test`, and LLDB's type index/search machinery. The `REQUIRES: lld` line is part of the build contract.

## Integration Points

This integrates with `SymbolFileDWARF` type indexing and name lookup, particularly for types whose lexical context is a function rather than namespace/global scope. It is a small regression target for debugger type lookup APIs.

## Risks

The risk is ambiguity or omission of local types in accelerator tables and LLDB's type map. Since the test is XFAILed, it is also a documentation risk: changes may accidentally alter expected output without converting the test to a real pass condition.

## Test and Build Signals

Build signals are successful Clang and lld invocation. Test signals are currently governed by `XFAIL: *`; if enabled, FileCheck should observe the expected `NAME` result for `foo` type lookup.
