# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_stacktrace_printer_test.cpp

## Purpose
This file tests formatted stack trace rendering used in sanitizer reports.

## Important APIs/Data Structures
It defines `TestFormattedStackTracePrinter`, derived from `FormattedStackTracePrinter`, and exercises rendering of `AddressInfo` source locations, module locations, and stack frames. GoogleMock regex matchers verify output shape.

## Control Flow
Tests construct address/module metadata with varying function, file, line, column, module, offset, and frame-index fields, render them through the printer, and compare with expected text patterns.

## Dependencies
The file depends on `sanitizer_stacktrace_printer.h`, interception declarations, GoogleTest, and GoogleMock.

## Integration Points
The printer formats user-facing sanitizer stack traces, symbolized source locations, and module offsets.

## Risks
Formatting tests are intentionally brittle to output changes. Any report format update must adjust these expectations with care because downstream tools may parse sanitizer output.

## Test/Build Signals
Passing indicates current frame/source/module formatting remains stable for sanitizer report generation.
