# Research: sources/llvm-project/lldb/test/API/lang/cpp/subst_template_type_param/TestSubstTemplateTypeParam.py

## Purpose
Test SubstTemplateTypeParam types which are produced as type sugar when template type parameters are used for example as field types. It tests the subst template type param fixture by building or loading the listed debuggee sources and checking debugger-visible behavior rather than normal application output.

## Important APIs and Data Structures
The test declarations are `TestCase(TestBase)`, with test methods `test_typedef`. Imports are `lldb`, `lldbsuite.test.lldbutil`, `lldbsuite.test.lldbtest`, `lldbsuite.test`. Decorators and gates are no decorators detected. Important LLDB/test helper calls include `target.EvaluateExpression`, `self.assertSuccess`, `self.assertEqual`; embedded debugger commands or expressions include `X<int> x; x.f = 123; x`.

## Control Flow
The harness follows the LLDB API pattern: build or prepare the target, set any breakpoints, launch or run debugger commands, stop at the expected program state, and assert on expressions, variables, frames, types, or output. Breakpoint setup snippets include no explicit breakpoint creation snippets detected. The file contains 4 assertion/expectation tokens, so pass/fail is encoded in debugger checks.

## Dependencies
Same-directory listed companions: No same-directory companion is listed in this work item. The harness depends on LLDB's Python test framework modules imported above, on source marker comments and symbol names in the companion fixture, and on debug info rich enough for the queried language feature.

## Integration Points
This file integrates with the LLDB test runner as a Python API test. Its integration surface is the compiled artifact: breakpoints, expression evaluation, stepping, type lookup, Objective-C runtime information, module imports, or disassembly must line up with the companion source files.

## Risks
The fragile areas are exact expression spelling, breakpoint marker text, platform/compiler decorators, diagnostic text, and debug-info differences between compilers or standard libraries. A small source rename or line-marker move can invalidate the harness even when the program still compiles.

## Test and Build Signals
Passing signals are a successful build, valid target/process/frame state where applicable, expected breakpoint stops, and all assertions or `expect` checks matching LLDB output. Failure signals include skipped decorators, invalid breakpoints, expression errors, changed type names, wrong stepping destinations, or missing runtime/module metadata.
