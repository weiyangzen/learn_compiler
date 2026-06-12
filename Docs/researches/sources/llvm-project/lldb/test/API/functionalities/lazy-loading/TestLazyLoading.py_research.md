# Research: sources/llvm-project/lldb/test/API/functionalities/lazy-loading/TestLazyLoading.py

## Purpose
- Test driver for tests lazy Clang AST declaration materialization while evaluating expressions.
- The file belongs to the `lazy-loading` fixture area and should be read with the companion files in the same listed subset.

## Important APIs/Data Structures
- Defines `TestCase(TestBase)` as a test/plugin class.
- Key callable: `TestCase.setUp`.
- Key callable: `TestCase.assert_no_decls_loaded`.
- Key callable: `TestCase.get_ast_dump`.
- Key callable: `TestCase.decl_in_line`.
- Key callable: `TestCase.decl_completed_in_line`.
- Key callable: `TestCase.assert_decl_loaded`.
- Key callable: `TestCase.assert_decl_not_completed`.
- Key callable: `TestCase.assert_decl_not_loaded`.
- Key callable: `TestCase.clean_setup`.
- Key callable: `TestCase.test_arithmetic_expression_in_main`.
- Key callable: `TestCase.test_printing_local_variable_in_other_struct_func`.
- Key callable: `TestCase.test_printing_struct_with_multiple_locals`.
- Key callable: `TestCase.test_addr_of_struct`.
- Key callable: `TestCase.test_class_function_access_member`.
- Uses LLDB API entry point `lldb.SBCommandReturnObject`.
- Uses LLDB API entry point `lldbutil.run_to_source_breakpoint`.
- Uses LLDB API entry point `lldb.SBFileSpec`.
- Command/test helper call: `self.build`.
- Command/test helper call: `self.expect`.

## Control Flow
- Setup/build methods prepare the fixture through `self.build()`, `file`, target creation, source breakpoints, or launch info.
- Test methods drive LLDB through SB API calls and command-interpreter helpers, then assert process state, breakpoints, symbols, types, memory, or command output.
- Decorators gate platform, architecture, debug-info, or expected-failure cases so the test runs only where the fixture behavior is supported.

## Dependencies
- Depends on `from lldbsuite.test.decorators import *`.
- Depends on `from lldbsuite.test.lldbtest import *`.
- Depends on `from lldbsuite.test import lldbutil`.
- Applies decorator/condition `add_test_categories(['dwarf'])`.

## Integration Points
- Integrates with the LLDB API test harness through `TestBase` conventions, build artifacts, and command execution.
- Pairs with source/build artifacts in `sources/llvm-project/lldb/test/API/functionalities/lazy-loading` from the provided file list.
- Uses fixture source comments, symbol names, JSON payloads, or process events as external observation points.

## Risks
- The test is sensitive to exact source markers, symbol names, stop reasons, and output substrings.
- Platform decorators encode known unsupported or flaky behavior; changing build flags or target triples can alter expectations.
- Async process tests, dynamic-loader tests, and remote tests can fail from timing or loader-path differences rather than core logic changes.

## Test and Build Signals
- Contains assertion calls such as `self.assert_decl_not_loaded`, `self.assertTrue`, `self.assert_no_decls_loaded`, `self.assert_decl_loaded`, `self.assert_decl_not_completed`.
- Skip/expected-failure decorators are part of the tested contract and document platform coverage.
- Declares `NO_DEBUG_INFO_TESTCASE`, so the scenario does not depend on standard debug-info matrix expansion.
- Builds the local fixture through the LLDB test harness before creating targets or running commands.
