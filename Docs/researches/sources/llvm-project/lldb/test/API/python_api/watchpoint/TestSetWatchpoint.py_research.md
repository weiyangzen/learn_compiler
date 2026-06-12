# Research: sources/llvm-project/lldb/test/API/python_api/watchpoint/TestSetWatchpoint.py

## Purpose
- Carries the LLDB API test described by its module docstring: "Use lldb Python SBValue API to create a watchpoint for read_write of 'globl' var."
- The test surface is watchpoint/watch-location behavior, including creation, iteration, access type, ignore count, or conditions depending on the class methods.

## Important APIs/Data Structures
- `SetWatchpointAPITestCase` derives from `TestBase` and defines test entry points `test_watch_val`, `test_watch_variable`; helper/setup methods include `setUp`, `_test_watch_val`.
- Important API calls and harness hooks seen in the file include `expectedFailureAll`, `self.build`, `self.dbg.CreateTarget`, `target.BreakpointCreateByLocation`, `target.LaunchSimple`, `target.GetProcess`, `lldbutil.get_stopped_thread`, `thread.GetFrameAtIndex`, `process.GetState`, `self.runCmd`, `target.GetWatchpointAtIndex`, `lldb.SBAddress`, `target.CreateValueFromAddress`, `frame0.FindValue`.
- Decorators constrain execution or expected outcomes: `expectedFailureAll(archs=['s390x'])`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Runtime flow depends on launching or attaching to an inferior, stopping at a breakpoint/watchpoint/event, and validating state through SB API or DAP responses before continuing or exiting.
- Some checks route through LLDB command interpreter text commands, so command success and emitted output are part of the control path.

## Dependencies
- Imports: `lldb`, `from lldbsuite.test.decorators`, `from lldbsuite.test.lldbtest`, `from lldbsuite.test`.
- Uses `line_number(...)` markers in adjacent C/C++ fixtures, so comments in those files are part of the test contract.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/python_api/watchpoint` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).
- Uses `lldbutil` helpers for common launch, breakpoint, file, formatter, or stopped-thread operations.

## Risks
- Platform decorators indicate known portability boundaries; removing or changing them can expose unsupported OS, architecture, debug-info, or runtime behavior.
- Value-format assertions depend on compiler debug info, type formatters, and exact SBValue child layout.
- Watchpoint behavior depends on hardware watchpoint availability and target architecture support.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `test_watch_val`, `test_watch_variable`.
- Build signal is a successful LLDB API test-suite build of the local fixture before launch/attach.
- Assertions look for scenario-specific strings or state such as `Use lldb Python SBValue API to create a watchpoint for read_write of 'globl' var.`, `Exercise SBValue.Watch() API to set a watchpoint.`, `Exercise some watchpoint APIs when the watchpoint is created as a variable watchpoint.`, `The thread stopped due to watchpoint`, `watchpoint set variable -w read_write -- global`, `Successfully found the variable and set a watchpoint`.
