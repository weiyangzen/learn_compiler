# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/breakpoint_command/TestBreakpointCommand.py

## Purpose
`sources/llvm-project/lldb/test/API/functionalities/breakpoint/breakpoint_command/TestBreakpointCommand.py` is a Python LLDB API test/support file for LLDB breakpoint behavior. It defines 11 discovered test method(s) in BreakpointCommandTestCase and encodes expected debugger behavior through harness commands, API calls, and assertions.

## Important APIs/data structures
- Test classes: BreakpointCommandTestCase (TestBase).
- Functions/methods: test_breakpoint_command_sequence, test_script_parameters, test_commands_on_creation, test_breakpoints_with_relative_path_line_tables, test_breakpoints_with_bad_aranges, setUp, test_delete_all_breakpoints, breakpoint_command_sequence, breakpoint_command_script_parameters, breakpoint_commands_on_creation, test_add_commands_by_breakpoint_name, test_breakpoint_delete_disabled, ... .
- Test entry points: test_breakpoint_command_sequence, test_script_parameters, test_commands_on_creation, test_breakpoints_with_relative_path_line_tables, test_breakpoints_with_bad_aranges, test_delete_all_breakpoints, test_add_commands_by_breakpoint_name, test_breakpoint_delete_disabled, test_breakpoints_auto_source_map_relative, test_breakpoint_statistics_hitcount, ... .
- Embedded LLDB/driver command strings include: settings clear target.source-map; settings set auto-confirm true; run; breakpoint delete; process continue; process status; breakpoint command add -s command -o 'frame variable --show-types --scope' 1 4; breakpoint command add -s python -o 'import side_effect; side_effect.one_liner = "one l...; command script import --allow-reload ./bktptcmd.py; breakpoint command add --python-function bktptcmd.function 3.

## Control Flow
- The test runner discovers the `test*` methods, applies decorators, then each method builds or locates its fixture and drives LLDB commands/API calls.
- Command-oriented checks execute LLDB commands and match expected output/state transitions after launch, continue, stop, or query operations.
- Assertions and `expect` calls encode the observable pass/fail signals.

## Dependencies
- Imports: json, lldb, lldbsuite.test.decorators:*, lldbsuite.test.lldbtest:*, lldbsuite.test:lldbutil,lldbplatformutil, os, side_effect.
- Decorators/platform gates: expectedFailureAll(oslist=['windows'], bugnumber='llvm.org/pr24528'); no_debug_info_test; skipIf(oslist=['windows']); skipIf(oslist=['windows'], bugnumber='llvm.org/pr44431'); skipIf(oslist=no_match(['linux'])).

## Integration Points
- Integrates with the LLDB API test harness through lldbsuite TestBase utilities, decorators, and command expectation helpers.
- Coordinates with adjacent Python callback modules in the same test directory for command callback behavior.
- Touches host resources such as files, subprocesses, sockets, or temporary directories as part of the test setup.

## Risks
- Behavior is platform/toolchain-sensitive, as shown by decorators and expected-failure or skip annotations.
- The test can be sensitive to debug info quality, stop reasons, thread scheduling, and exact LLDB command output.

## test/build signals
- Discovered test methods: test_breakpoint_command_sequence, test_script_parameters, test_commands_on_creation, test_breakpoints_with_relative_path_line_tables, test_breakpoints_with_bad_aranges, test_delete_all_breakpoints, test_add_commands_by_breakpoint_name, test_breakpoint_delete_disabled.
- Skip/xfail decorators are part of the expected buildbot signal.
- A useful validation is running this file through `dotest.py` for its containing API-test directory after fixture build.
