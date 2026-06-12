# Research: sources/llvm-project/lldb/test/API/lang/cpp/template/TestTemplateArgs.py

## Purpose
Test that C++ template classes that have integer parameters work correctly. We must reconstruct the types correctly so the template types are correct and display correctly, and also make sure the expression parser works and is able the find all needed functions when evaluating expressions It tests the template fixture by building or loading the listed debuggee sources and checking debugger-visible behavior rather than normal application output.

## Important APIs and Data Structures
The test declarations are `TemplateArgsTestCase(TestBase)`, with test methods `test_integer_args`, `test_template_template_args`, `test_enum_args`. Imports are `lldb`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`, `lldbsuite.test`. Decorators and gates are `expectedFailureAll(bugnumber="llvm.org/pr28354", compiler="gcc")`, `skipIf(dwarf_version=["<", "4"])`. Important LLDB/test helper calls include `self.build`, `self.getBuildArtifact`, `self.assertTrue`, `lldbutil.run_break_set_by_file_and_line`, `target.LaunchSimple`, `self.get_process_working_directory`, `self.assertEqual`, `process.GetState`, `lldbutil.get_stopped_thread`, `self.prepareProcess`, `frame.FindVariable`, `frame.EvaluateExpression`; embedded debugger commands or expressions include `testpos.getArg()`, `testneg.getArg()`, `member.getMember()`, `subclass.getMember()`.

## Control Flow
The harness follows the LLDB API pattern: build or prepare the target, set any breakpoints, launch or run debugger commands, stop at the expected program state, and assert on expressions, variables, frames, types, or output. Breakpoint setup snippets include no explicit breakpoint creation snippets detected. The file contains 35 assertion/expectation tokens, so pass/fail is encoded in debugger checks.

## Dependencies
Same-directory listed companions: `Makefile`, `main.cpp`. The harness depends on LLDB's Python test framework modules imported above, on source marker comments and symbol names in the companion fixture, and on debug info rich enough for the queried language feature.

## Integration Points
This file integrates with the LLDB test runner as a Python API test. Its integration surface is the compiled artifact: breakpoints, expression evaluation, stepping, type lookup, Objective-C runtime information, module imports, or disassembly must line up with the companion source files.

## Risks
The fragile areas are exact expression spelling, breakpoint marker text, platform/compiler decorators, diagnostic text, and debug-info differences between compilers or standard libraries. A small source rename or line-marker move can invalidate the harness even when the program still compiles.

## Test and Build Signals
Passing signals are a successful build, valid target/process/frame state where applicable, expected breakpoint stops, and all assertions or `expect` checks matching LLDB output. Failure signals include skipped decorators, invalid breakpoints, expression errors, changed type names, wrong stepping destinations, or missing runtime/module metadata.
