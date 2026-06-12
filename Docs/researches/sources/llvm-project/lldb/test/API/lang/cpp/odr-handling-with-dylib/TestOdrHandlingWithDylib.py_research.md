# Research: sources/llvm-project/lldb/test/API/lang/cpp/odr-handling-with-dylib/TestOdrHandlingWithDylib.py

## Purpose
Tests that the expression evaluator is able to deal with types whose definitions conflict across multiple LLDB modules (in this case the definition for 'class Service' in the main executable has an additional field compared to the definition found in the dylib). This causes the ASTImporter to detect a name conflict while importing 'Service'. With LLDB's liberal ODRHandlingType the ASTImporter happily creates a conflicting AST node for 'Service' in the scratch ASTContext, leading to a crash down the line. It tests the odr handling with dylib fixture by building or loading the listed debuggee sources and checking debugger-visible behavior rather than normal application output.

## Important APIs and Data Structures
The test declarations are `OdrHandlingWithDylibTestCase(TestBase)`, with test methods `test`. Imports are `lldb`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`, `lldbsuite.test`. Decorators and gates are `skipIfTargetDoesNotSupportSharedLibraries()`, `skipIf(`. Important LLDB/test helper calls include `self.build`, `lldbutil.run_to_source_breakpoint`, `self.expect_expr`; embedded debugger commands or expressions include no direct command or expression strings detected.

## Control Flow
The harness follows the LLDB API pattern: build or prepare the target, set any breakpoints, launch or run debugger commands, stop at the expected program state, and assert on expressions, variables, frames, types, or output. Breakpoint setup snippets include no explicit breakpoint creation snippets detected. The file contains 0 assertion/expectation tokens, so pass/fail is encoded in debugger checks.

## Dependencies
Same-directory listed companions: `Makefile`, `main.cpp`, `plugin.cpp`, `plugin.h`, `service.cpp`, `service.h`. The harness depends on LLDB's Python test framework modules imported above, on source marker comments and symbol names in the companion fixture, and on debug info rich enough for the queried language feature.

## Integration Points
This file integrates with the LLDB test runner as a Python API test. Its integration surface is the compiled artifact: breakpoints, expression evaluation, stepping, type lookup, Objective-C runtime information, module imports, or disassembly must line up with the companion source files.

## Risks
The fragile areas are exact expression spelling, breakpoint marker text, platform/compiler decorators, diagnostic text, and debug-info differences between compilers or standard libraries. A small source rename or line-marker move can invalidate the harness even when the program still compiles.

## Test and Build Signals
Passing signals are a successful build, valid target/process/frame state where applicable, expected breakpoint stops, and all assertions or `expect` checks matching LLDB output. Failure signals include skipped decorators, invalid breakpoints, expression errors, changed type names, wrong stepping destinations, or missing runtime/module metadata.
