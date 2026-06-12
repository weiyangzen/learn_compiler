# Research: sources/llvm-project/lldb/test/API/functionalities/multi-breakpoint/TestMultiBreakpoint.py

## Purpose
- Test driver for tests gdb-remote multi-breakpoint packet behavior.
- The file belongs to the `multi-breakpoint` fixture area and should be read with the companion files in the same listed subset.

## Important APIs/Data Structures
- Defines `TestMultiBreakpoint(TestBase)` as a test/plugin class.
- Key callable: `TestMultiBreakpoint.check_invalid_packet`.
- Key callable: `TestMultiBreakpoint.send_packet`.
- Key callable: `TestMultiBreakpoint.assertMultiResponse`.
- Key callable: `TestMultiBreakpoint.get_function_address`.
- Key callable: `TestMultiBreakpoint.test_multi_breakpoint`.
- Uses LLDB API entry point `lldbutil.send_packet_get_reply`.
- Uses LLDB API entry point `lldb.SBFileSpec`.
- Uses LLDB API entry point `lldbutil.run_to_source_breakpoint`.
- Uses LLDB API entry point `lldbutil.get_qsupported_capabilities`.
- Command/test helper call: `self.build`.

## Control Flow
- Setup/build methods prepare the fixture through `self.build()`, `file`, target creation, source breakpoints, or launch info.
- Test methods drive LLDB through SB API calls and command-interpreter helpers, then assert process state, breakpoints, symbols, types, memory, or command output.
- Decorators gate platform, architecture, debug-info, or expected-failure cases so the test runs only where the fixture behavior is supported.

## Dependencies
- Depends on `json`.
- Depends on `lldb`.
- Depends on `from lldbsuite.test.decorators import *`.
- Depends on `from lldbsuite.test.lldbtest import *`.
- Depends on `from lldbsuite.test import lldbutil`.
- Depends on `from lldbsuite.test.gdbclientutils import *`.
- Applies decorator/condition `skipIfWindows`.
- Applies decorator/condition `skipIfOutOfTreeDebugserver`.
- Applies decorator/condition `skipIf(archs=no_match(['x86_64', 'arm64', 'aarch64']))`.

## Integration Points
- Integrates with the LLDB API test harness through `TestBase` conventions, build artifacts, and command execution.
- Pairs with source/build artifacts in `sources/llvm-project/lldb/test/API/functionalities/multi-breakpoint` from the provided file list.
- Uses fixture source comments, symbol names, JSON payloads, or process events as external observation points.

## Risks
- The test is sensitive to exact source markers, symbol names, stop reasons, and output substrings.
- Platform decorators encode known unsupported or flaky behavior; changing build flags or target triples can alter expectations.
- Async process tests, dynamic-loader tests, and remote tests can fail from timing or loader-path differences rather than core logic changes.

## Test and Build Signals
- Contains assertion calls such as `self.assertEqual`, `self.assertGreater`, `self.assertNotEqual`, `self.assertIn`, `self.assertMultiResponse`.
- Skip/expected-failure decorators are part of the tested contract and document platform coverage.
- Declares `NO_DEBUG_INFO_TESTCASE`, so the scenario does not depend on standard debug-info matrix expansion.
- Builds the local fixture through the LLDB test harness before creating targets or running commands.
