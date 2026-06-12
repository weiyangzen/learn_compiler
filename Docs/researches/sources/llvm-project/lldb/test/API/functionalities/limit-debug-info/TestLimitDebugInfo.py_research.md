# Research: sources/llvm-project/lldb/test/API/functionalities/limit-debug-info/TestLimitDebugInfo.py

## Purpose
- Test driver for tests type completion and expression behavior when debug info is intentionally incomplete.
- The file belongs to the `limit-debug-info` fixture area and should be read with the companion files in the same listed subset.

## Important APIs/Data Structures
- Defines `LimitDebugInfoTestCase(TestBase)` as a test/plugin class.
- Key callable: `LimitDebugInfoTestCase._check_type`.
- Key callable: `LimitDebugInfoTestCase._check_debug_info_is_limited`.
- Key callable: `LimitDebugInfoTestCase._check_incomplete_frame_variable_output`.
- Key callable: `LimitDebugInfoTestCase.test_one_and_two_debug`.
- Key callable: `LimitDebugInfoTestCase.test_two_debug`.
- Key callable: `LimitDebugInfoTestCase.test_one_debug`.
- Uses LLDB API entry point `lldbutil.run_to_name_breakpoint`.
- Uses LLDB API entry point `lldb.SBFileSpec`.
- Command/test helper call: `self.build`.
- Command/test helper call: `self.dbg.CreateTarget`.
- Command/test helper call: `self.expect_expr`.
- Command/test helper call: `self.expect`.

## Control Flow
- Setup/build methods prepare the fixture through `self.build()`, `file`, target creation, source breakpoints, or launch info.
- Test methods drive LLDB through SB API calls and command-interpreter helpers, then assert process state, breakpoints, symbols, types, memory, or command output.
- Decorators gate platform, architecture, debug-info, or expected-failure cases so the test runs only where the fixture behavior is supported.

## Dependencies
- Depends on `os`.
- Depends on `lldb`.
- Depends on `from lldbsuite.test.decorators import *`.
- Depends on `from lldbsuite.test.lldbtest import *`.
- Depends on `from lldbsuite.test import lldbutil`.
- Applies decorator/condition `skipIfTargetDoesNotSupportSharedLibraries()`.
- Applies decorator/condition `skipIf(bugnumber='pr46284', debug_info='gmodules')`.
- Applies decorator/condition `skipIfWindows`.
- Applies decorator/condition `skipIf(compiler='clang', compiler_version=['<', '7.0'])`.

## Integration Points
- Integrates with the LLDB API test harness through `TestBase` conventions, build artifacts, and command execution.
- Pairs with source/build artifacts in `sources/llvm-project/lldb/test/API/functionalities/limit-debug-info` from the provided file list.
- Uses fixture source comments, symbol names, JSON payloads, or process events as external observation points.

## Risks
- The test is sensitive to exact source markers, symbol names, stop reasons, and output substrings.
- Platform decorators encode known unsupported or flaky behavior; changing build flags or target triples can alter expectations.
- Async process tests, dynamic-loader tests, and remote tests can fail from timing or loader-path differences rather than core logic changes.

## Test and Build Signals
- Contains assertion calls such as `self.assertTrue`, `self.assertEqual`, `self.assertFalse`, `self.assertGreater`.
- Skip/expected-failure decorators are part of the tested contract and document platform coverage.
- Builds the local fixture through the LLDB test harness before creating targets or running commands.
