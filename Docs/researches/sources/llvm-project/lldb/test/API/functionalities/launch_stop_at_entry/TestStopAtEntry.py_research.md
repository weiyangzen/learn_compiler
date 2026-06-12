# Research: sources/llvm-project/lldb/test/API/functionalities/launch_stop_at_entry/TestStopAtEntry.py

## Purpose
- Test driver for checks launch behavior when the process is requested to stop at the loader entry point.
- The file belongs to the `launch_stop_at_entry` fixture area and should be read with the companion files in the same listed subset.

## Important APIs/Data Structures
- Defines `TestStopAtEntry(TestBase)` as a test/plugin class.
- Key callable: `TestStopAtEntry.no_debugserver`.
- Key callable: `TestStopAtEntry.port_not_available`.
- Key callable: `TestStopAtEntry.test_stop_default_platform_sync`.
- Key callable: `TestStopAtEntry.test_stop_default_platform_async`.
- Key callable: `TestStopAtEntry.test_stop_remote_platform_sync`.
- Key callable: `TestStopAtEntry.test_stop_remote_platform_async`.
- Key callable: `TestStopAtEntry.do_test_stop_at_entry`.
- Key callable: `TestStopAtEntry.setup_remote_platform`.
- Uses LLDB API entry point `lldbutil.run_to_breakpoint_make_target`.
- Uses LLDB API entry point `lldb.SBError`.
- Uses LLDB API entry point `lldb.SBListener`.
- Uses LLDB API entry point `lldb.SBEvent`.
- Uses LLDB API entry point `lldb.SBProcess.GetStateFromEvent`.
- Uses LLDB API entry point `lldb.SBCommandReturnObject`.
- Uses LLDB API entry point `lldb.SBProcess.GetBroadcasterClassName`.
- Command/test helper call: `self.build`.
- Command/test helper call: `target.Launch`.
- Command/test helper call: `process.Continue`.
- Command/test helper call: `self.expect`.

## Control Flow
- Setup/build methods prepare the fixture through `self.build()`, `file`, target creation, source breakpoints, or launch info.
- Test methods drive LLDB through SB API calls and command-interpreter helpers, then assert process state, breakpoints, symbols, types, memory, or command output.
- Decorators gate platform, architecture, debug-info, or expected-failure cases so the test runs only where the fixture behavior is supported.

## Dependencies
- Depends on `lldb`.
- Depends on `from lldbsuite.test.decorators import *`.
- Depends on `from lldbsuite.test.lldbtest import *`.
- Depends on `from lldbsuite.test import lldbutil`.
- Depends on `from lldbgdbserverutils import get_debugserver_exe`.
- Depends on `os`.
- Depends on `platform`.
- Depends on `shutil`.
- Depends on `time`.
- Depends on `socket`.
- Applies decorator/condition `skipUnlessDarwin`.
- Applies decorator/condition `skipIfRemote`.
- Applies decorator/condition `skipTestIfFn(no_debugserver)`.
- Applies decorator/condition `skipTestIfFn(port_not_available)`.

## Integration Points
- Integrates with the LLDB API test harness through `TestBase` conventions, build artifacts, and command execution.
- Pairs with source/build artifacts in `sources/llvm-project/lldb/test/API/functionalities/launch_stop_at_entry` from the provided file list.
- Uses fixture source comments, symbol names, JSON payloads, or process events as external observation points.

## Risks
- The test is sensitive to exact source markers, symbol names, stop reasons, and output substrings.
- Platform decorators encode known unsupported or flaky behavior; changing build flags or target triples can alter expectations.
- Async process tests, dynamic-loader tests, and remote tests can fail from timing or loader-path differences rather than core logic changes.

## Test and Build Signals
- Contains assertion calls such as `self.assertSuccess`, `self.assertEqual`, `self.assertTrue`, `self.assertState`.
- Skip/expected-failure decorators are part of the tested contract and document platform coverage.
- Declares `NO_DEBUG_INFO_TESTCASE`, so the scenario does not depend on standard debug-info matrix expansion.
- Builds the local fixture through the LLDB test harness before creating targets or running commands.
