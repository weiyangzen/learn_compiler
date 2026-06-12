# Research: sources/llvm-project/lldb/tools/lldb-test/FormatUtil.cpp

## Purpose
This file implements line-oriented and binary formatting helpers for `lldb-test` output.

## Important APIs/Data Structures
Important APIs are `LinePrinter::Line::~Line`, `LinePrinter` constructor, `Indent`, `Unindent`, `NewLine`, and two `formatBinary` overloads. It uses LLVM `format_bytes_with_ascii`.

## Control Flow
Creating a `LinePrinter::Line` indents the stream; destroying it emits a newline. `Indent`/`Unindent` adjust current indentation. `formatBinary` prints labeled byte arrays with ASCII rendering, handling empty data specially.

## Dependencies
It depends on `FormatUtil.h` and LLVM formatting utilities.

## Integration Points
`lldb-test` code can use `LinePrinter` to produce stable, readable nested output for test checks.

## Risks
RAII newline emission depends on move-only `Line` lifetime; accidental temporaries can affect formatting. Binary formatting parameters fix bytes-per-line/grouping choices.

## Test/Build Signals
Signals are successful `lldb-test` build and stable FileCheck-style output from commands that use these helpers.
