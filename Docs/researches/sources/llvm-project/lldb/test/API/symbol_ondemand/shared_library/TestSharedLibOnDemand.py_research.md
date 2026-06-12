# Research: sources/llvm-project/lldb/test/API/symbol_ondemand/shared_library/TestSharedLibOnDemand.py

## Purpose
- Carries the LLDB API test described by its module docstring: "Test that types defined in shared libraries work correctly."

## Important APIs/Data Structures
- `SharedLibTestCase` derives from `TestBase` and defines test entry points `test_source_line_breakpoint`, `test_symbolic_breakpoint`, `test_global_variable_hydration`; helper/setup methods include `setUp`, `common_setup`.
- Important API calls and harness hooks seen in the file include `self.dbg.SetAsync`, `self.runCmd`, `self.dbg.CreateTarget`, `self.build`, `lldbutil.run_break_set_by_file_and_line`, `self.target.LaunchSimple`, `self.expect`, `lldbutil.check_breakpoint`, `process.GetSelectedThread`, `lldbutil.run_break_set_by_symbol`, `leaf_frame.GetLineEntry().GetFileSpec().GetFilename`, `leaf_frame.GetLineEntry().GetLine`, `parent_frame.GetLineEntry().GetFileSpec().GetFilename`, `parent_frame.GetLineEntry().GetLine`.
- Decorators constrain execution or expected outcomes: `skipIfWindows`, `skipIfTargetDoesNotSupportSharedLibraries()`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Runtime flow depends on launching or attaching to an inferior, stopping at a breakpoint/watchpoint/event, and validating state through SB API or DAP responses before continuing or exiting.
- Some checks route through LLDB command interpreter text commands, so command success and emitted output are part of the control path.

## Dependencies
- Imports: `lldb`, `from lldbsuite.test.decorators`, `from lldbsuite.test.lldbtest`, `lldbsuite.test.lldbutil`.
- Uses `line_number(...)` markers in adjacent C/C++ fixtures, so comments in those files are part of the test contract.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/symbol_ondemand/shared_library` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).
- Uses `lldbutil` helpers for common launch, breakpoint, file, formatter, or stopped-thread operations.

## Risks
- Platform decorators indicate known portability boundaries; removing or changing them can expose unsupported OS, architecture, debug-info, or runtime behavior.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `test_source_line_breakpoint`, `test_symbolic_breakpoint`, `test_global_variable_hydration`.
- Build signal is a successful LLDB API test-suite build of the local fixture before launch/attach.
- Assertions look for scenario-specific strings or state such as `// Set breakpoint 0 here.`, `settings set symbols.load-on-demand true`, `thread list`, `target variable --shlib a.out`, `Breakpoint in a.out should have hydrated the debug info`, `shared library should not have debug info by default`.
