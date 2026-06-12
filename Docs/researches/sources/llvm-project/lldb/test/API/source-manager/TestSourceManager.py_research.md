# Research: sources/llvm-project/lldb/test/API/source-manager/TestSourceManager.py

## Purpose
- Carries the LLDB API test described by its module docstring: "Test lldb core component: SourceManager. Test cases: o test_display_source_python: Test display of source using the SBSourceManager API. o test_modify_source_file_while_debugging: Test the caching mechanism of the source manager."

## Important APIs/Data Structures
- `SourceManagerTestCase` derives from `TestBase` and defines test entry points `test_display_source_python_dumb_terminal`, `test_display_source_python_ansi_terminal`, `test_display_source_python_ansi_terminal_syntax_highlighting`, `test_move_and_then_display_source`, `test_modify_source_file_while_debugging`, `test_set_breakpoint_with_absolute_path`, `test_artificial_source_location`, `test_source_cache_dump_and_clear` among others; helper/setup methods include `setUp`, `modify_content`, `get_expected_stop_column_number`, `do_display_source_python_api`.
- Important API calls and harness hooks seen in the file include `self.build`, `self.runCmd`, `self.dbg.CreateTarget`, `target.LaunchSimple`, `self.dbg.SetUseColor`, `lldb.SBFileSpec`, `self.dbg.GetSourceManager`, `lldb.SBStream`, `self.get_expected_stop_column_number`, `self.expect`, `lldbutil.mkdir_p`, `lldbutil.run_break_set_by_file_and_line`, `lldbutil.run_to_breakpoint_make_target`, `target.FindFunctions`.
- Decorators constrain execution or expected outcomes: `add_test_categories(['pyapi'])`, `skipIf(oslist=['windows'], bugnumber='llvm.org/pr44431')`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Runtime flow depends on launching or attaching to an inferior, stopping at a breakpoint/watchpoint/event, and validating state through SB API or DAP responses before continuing or exiting.
- Some checks route through LLDB command interpreter text commands, so command success and emitted output are part of the control path.

## Dependencies
- Imports: `os`, `io`, `stat`, `lldb`, `from lldbsuite.test.decorators`, `from lldbsuite.test.lldbtest`, `from lldbsuite.test`.
- Uses `line_number(...)` markers in adjacent C/C++ fixtures, so comments in those files are part of the test contract.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/source-manager` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).
- Uses `lldbutil` helpers for common launch, breakpoint, file, formatter, or stopped-thread operations.

## Risks
- Platform decorators indicate known portability boundaries; removing or changing them can expose unsupported OS, architecture, debug-info, or runtime behavior.
- Timing, process scheduling, pseudo-terminal, or timeout behavior can make this test sensitive under slow or remote builders.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `test_display_source_python_dumb_terminal`, `test_display_source_python_ansi_terminal`, `test_display_source_python_ansi_terminal_syntax_highlighting`, `test_move_and_then_display_source`, `test_modify_source_file_while_debugging`, `test_set_breakpoint_with_absolute_path`, `test_artificial_source_location`, `test_source_cache_dump_and_clear`, `test_source_cache_interactions`.
- Build signal is a successful LLDB API test-suite build of the local fixture before launch/attach.
- Assertions look for scenario-specific strings or state such as `Test that target.source-map settings work by moving main.c to hidden/main.c.`, `Modify a source file while debugging the executable.`, `Hello lldb`, `settings set target.source-map /a/b/c/d/e /q/r/s/t/u`, `settings show target.source-map`, `source list -n main`.
