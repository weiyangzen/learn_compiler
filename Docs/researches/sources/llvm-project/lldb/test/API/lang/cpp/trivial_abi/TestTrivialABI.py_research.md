# Research: sources/llvm-project/lldb/test/API/lang/cpp/trivial_abi/TestTrivialABI.py

## Purpose
Test that we work properly with classes with the trivial_abi attribute It tests the trivial abi fixture by building or loading the listed debuggee sources and checking debugger-visible behavior rather than normal application output.

## Important APIs and Data Structures
The test declarations are `TestTrivialABI(TestBase)`, with test methods `test_call_trivial`, `test_call_nontrivial`. Imports are `lldb`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`, `lldbsuite.test`. Decorators and gates are `skipUnlessSupportedTypeAttribute("trivial_abi")`, `expectedFailureAll(oslist=["windows"], bugnumber="llvm.org/pr37995")`, `expectedFailureAll(`, `expectedFailureAll(oslist=["windows"], bugnumber="llvm.org/pr36870")`. Important LLDB/test helper calls include `self.build`, `self.expr_test`, `self.assertSuccess`, `self.assertEqual`, `frame.FindVariable`, `self.check_value`, `frame.EvaluateExpression`, `lldbutil.run_to_source_breakpoint`, `self.check_frame`, `lldbutil.continue_to_breakpoint`; embedded debugger commands or expressions include no direct command or expression strings detected.

## Control Flow
The harness follows the LLDB API pattern: build or prepare the target, set any breakpoints, launch or run debugger commands, stop at the expected program state, and assert on expressions, variables, frames, types, or output. Breakpoint setup snippets include no explicit breakpoint creation snippets detected. The file contains 4 assertion/expectation tokens, so pass/fail is encoded in debugger checks.

## Dependencies
Same-directory listed companions: `Makefile`, `main.cpp`. The harness depends on LLDB's Python test framework modules imported above, on source marker comments and symbol names in the companion fixture, and on debug info rich enough for the queried language feature.

## Integration Points
This file integrates with the LLDB test runner as a Python API test. Its integration surface is the compiled artifact: breakpoints, expression evaluation, stepping, type lookup, Objective-C runtime information, module imports, or disassembly must line up with the companion source files.

## Risks
The fragile areas are exact expression spelling, breakpoint marker text, platform/compiler decorators, diagnostic text, and debug-info differences between compilers or standard libraries. A small source rename or line-marker move can invalidate the harness even when the program still compiles.

## Test and Build Signals
Passing signals are a successful build, valid target/process/frame state where applicable, expected breakpoint stops, and all assertions or `expect` checks matching LLDB output. Failure signals include skipped decorators, invalid breakpoints, expression errors, changed type names, wrong stepping destinations, or missing runtime/module metadata.
