# Research: sources/llvm-project/lldb/test/API/functionalities/interactive_scripted_process/TestInteractiveScriptedProcess.py

## Purpose
- Test driver for exercises LLDB scripted process plugins that mirror or multiplex a real inferior process.
- The file belongs to the `interactive_scripted_process` fixture area and should be read with the companion files in the same listed subset.

## Important APIs/Data Structures
- Defines `TestInteractiveScriptedProcess(TestBase)` as a test/plugin class.
- Key callable: `TestInteractiveScriptedProcess.setUp`.
- Key callable: `TestInteractiveScriptedProcess.test_passthrough_launch`.
- Key callable: `TestInteractiveScriptedProcess.test_multiplexed_launch`.
- Key callable: `TestInteractiveScriptedProcess.duplicate_target`.
- Key callable: `TestInteractiveScriptedProcess.get_launch_info`.
- Key callable: `TestInteractiveScriptedProcess.multiplex`.
- Key callable: `TestInteractiveScriptedProcess.passthrough_launch`.
- Uses LLDB API entry point `lldb.SBFileSpec`.
- Uses LLDB API entry point `lldbutil.run_break_set_by_source_regexp`.
- Uses LLDB API entry point `lldbutil.fetch_next_event`.
- Uses LLDB API entry point `lldb.SBError`.
- Uses LLDB API entry point `lldb.SBStructuredData`.
- Uses LLDB API entry point `lldb.SBLaunchInfo`.
- Uses LLDB API entry point `lldb.SBListener`.
- Uses LLDB API entry point `lldb.SBProcess.GetStateFromEvent`.
- Uses LLDB API entry point `lldb.SBProcess.GetProcessFromEvent`.
- Uses LLDB API entry point `lldb.SBProcess.GetBroadcasterClass`.
- Command/test helper call: `self.build`.
- Command/test helper call: `self.runCmd`.
- Command/test helper call: `self.mux_process.Continue`.
- Command/test helper call: `even_target.Launch`.
- Command/test helper call: `odd_target.Launch`.
- Command/test helper call: `odd_target.BreakpointCreateBySourceRegex`.
- Command/test helper call: `self.mux_target.GetBreakpointAtIndex`.
- Command/test helper call: `odd_process.Continue`.
- Command/test helper call: `self.dbg.CreateTargetWithFileAndTargetTriple`.
- Command/test helper call: `self.mux_target.Launch`.
- Command/test helper call: `self.mux_target.GetNumBreakpoints`.
- Command/test helper call: `odd_target.GetNumBreakpoints`.

## Control Flow
- Setup/build methods prepare the fixture through `self.build()`, `file`, target creation, source breakpoints, or launch info.
- Test methods drive LLDB through SB API calls and command-interpreter helpers, then assert process state, breakpoints, symbols, types, memory, or command output.
- Decorators gate platform, architecture, debug-info, or expected-failure cases so the test runs only where the fixture behavior is supported.

## Dependencies
- Depends on `lldb`.
- Depends on `lldbsuite.test.lldbutil`.
- Depends on `from lldbsuite.test.decorators import *`.
- Depends on `from lldbsuite.test.lldbtest import *`.
- Depends on `json`.
- Depends on `os`.
- Applies decorator/condition `skipUnlessDarwin`.
- Applies decorator/condition `skipIfDarwin`.

## Integration Points
- Integrates with the LLDB API test harness through `TestBase` conventions, build artifacts, and command execution.
- Pairs with source/build artifacts in `sources/llvm-project/lldb/test/API/functionalities/interactive_scripted_process` from the provided file list.
- Uses fixture source comments, symbol names, JSON payloads, or process events as external observation points.

## Risks
- The test is sensitive to exact source markers, symbol names, stop reasons, and output substrings.
- Platform decorators encode known unsupported or flaky behavior; changing build flags or target triples can alter expectations.
- Async process tests, dynamic-loader tests, and remote tests can fail from timing or loader-path differences rather than core logic changes.

## Test and Build Signals
- Contains assertion calls such as `self.assertEqual`, `self.assertSuccess`, `self.assertTrue`, `self.assertState`, `self.assertGreater`.
- Skip/expected-failure decorators are part of the tested contract and document platform coverage.
- Declares `NO_DEBUG_INFO_TESTCASE`, so the scenario does not depend on standard debug-info matrix expansion.
- Builds the local fixture through the LLDB test harness before creating targets or running commands.
