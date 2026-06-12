# Research: sources/llvm-project/lldb/test/API/lang/cpp/scratch-context-merging/structs/TestCppScratchContextMergingStructs.py

## Purpose
This tests LLDB's ability to merge structs into the shared per-target Clang ASTContext. This just focuses on indirect imports (i.e., a declaration gets imported from the lldb::Module AST into the expression AST and then the declaration gets imported to the scratch AST because it is part of the ValueObject type of the result) and direct imports (i.e., a declaration gets directly imported from a lldb::Module AST to the scratch AST, e.g., via 'frame var'). It tests the scratch context merging fixture by building or loading the listed debuggee sources and checking debugger-visible behavior rather than normal application output.

## Important APIs and Data Structures
The test declarations are `TestCase(TestBase)`, with test methods `test_direct_and_indirect`, `test_indirect_and_indirect`, `test_indirect_and_direct`, `test_direct_and_direct`. Imports are `lldb`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`, `lldbsuite.test`. Decorators and gates are `no_debug_info_test`. Important LLDB/test helper calls include `self.build`, `lldbutil.run_to_source_breakpoint`, `self.expect_expr`, `self.expect_var_path`, `self.fail`, `self.do_pass`, `self.pull_in_and_merge`, `self.common_setup`, `self.do_tests`; embedded debugger commands or expressions include no direct command or expression strings detected.

## Control Flow
The harness follows the LLDB API pattern: build or prepare the target, set any breakpoints, launch or run debugger commands, stop at the expected program state, and assert on expressions, variables, frames, types, or output. Breakpoint setup snippets include no explicit breakpoint creation snippets detected. The file contains 0 assertion/expectation tokens, so pass/fail is encoded in debugger checks.

## Dependencies
Same-directory listed companions: `Makefile`, `main.cpp`. The harness depends on LLDB's Python test framework modules imported above, on source marker comments and symbol names in the companion fixture, and on debug info rich enough for the queried language feature.

## Integration Points
This file integrates with the LLDB test runner as a Python API test. Its integration surface is the compiled artifact: breakpoints, expression evaluation, stepping, type lookup, Objective-C runtime information, module imports, or disassembly must line up with the companion source files.

## Risks
The fragile areas are exact expression spelling, breakpoint marker text, platform/compiler decorators, diagnostic text, and debug-info differences between compilers or standard libraries. A small source rename or line-marker move can invalidate the harness even when the program still compiles.

## Test and Build Signals
Passing signals are a successful build, valid target/process/frame state where applicable, expected breakpoint stops, and all assertions or `expect` checks matching LLDB output. Failure signals include skipped decorators, invalid breakpoints, expression errors, changed type names, wrong stepping destinations, or missing runtime/module metadata.
