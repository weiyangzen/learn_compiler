# Research: sources/llvm-project/lldb/test/API/python_api/value/change_values/TestChangeValueAPI.py

## Purpose
- Carries the LLDB API test described by its module docstring: "Test some SBValue APIs."
- The test surface is SBValue and expression-value behavior, including reading, changing, formatting, or update semantics.

## Important APIs/Data Structures
- `ChangeValueAPITestCase` derives from `TestBase` and defines test entry points `test_change_value`; helper/setup methods include `setUp`.
- Important API calls and harness hooks seen in the file include `expectedFlakeyLinux`, `expectedFailureAll`, `self.build`, `self.dbg.CreateTarget`, `target.BreakpointCreateByLocation`, `target.LaunchSimple`, `lldbutil.get_stopped_thread`, `thread.GetFrameAtIndex`, `lldb.SBError`, `frame0.FindVariable`, `val_value.GetValueAsSigned`, `val_value.SetValueFromCString`, `mine_value.GetChildMemberWithName`, `mine_second_value.GetValueAsUnsigned`.
- Decorators constrain execution or expected outcomes: `expectedFlakeyLinux('llvm.org/pr25652')`, `expectedFailureAll(oslist=['windows'], bugnumber='llvm.org/pr24772')`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Runtime flow depends on launching or attaching to an inferior, stopping at a breakpoint/watchpoint/event, and validating state through SB API or DAP responses before continuing or exiting.
- Some checks route through LLDB command interpreter text commands, so command success and emitted output are part of the control path.

## Dependencies
- Imports: `lldb`, `from lldbsuite.test.decorators`, `from lldbsuite.test.lldbtest`, `from lldbsuite.test`.
- Uses `line_number(...)` markers in adjacent C/C++ fixtures, so comments in those files are part of the test contract.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/python_api/value/change_values` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).
- Uses `lldbutil` helpers for common launch, breakpoint, file, formatter, or stopped-thread operations.

## Risks
- Platform decorators indicate known portability boundaries; removing or changing them can expose unsupported OS, architecture, debug-info, or runtime behavior.
- Value-format assertions depend on compiler debug info, type formatters, and exact SBValue child layout.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `test_change_value`.
- Build signal is a successful LLDB API test-suite build of the local fixture before launch/attach.
- Assertions look for scenario-specific strings or state such as `// Stop here and set values`, `// Stop here and check values`, `// Set a breakpoint here at the end`, `There should be a thread stopped due to breakpoint condition`, `Got a valid frame.`, `Got a value from val`.
