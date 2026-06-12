# Research: sources/llvm-project/lldb/test/API/python_api/value/change_values/libcxx/map/TestChangeMapValue.py

## Purpose
- Carries the LLDB API test described by its module docstring: "Test change libc++ map values."
- The test surface is SBValue and expression-value behavior, including reading, changing, formatting, or update semantics.

## Important APIs/Data Structures
- `LibcxxChangeValueTestCase` derives from `TestBase` and defines test entry points `test`; helper/setup methods include `setUp`.
- Important API calls and harness hooks seen in the file include `expectedFailureAll`, `self.build`, `self.runCmd`, `self.target().FindBreakpointByID`, `self.dbg.GetSelectedTarget`, `target.GetProcess`, `lldbutil.get_stopped_thread`, `thread.GetFrameAtIndex`, `frame0.FindVariable`, `val_value.GetChildMemberWithName`, `pair0.GetChildMemberWithName`, `pair0_second.SetValueFromCString`, `pair0_second.GetValueAsUnsigned`, `lldbutil.run_break_set_by_source_regexp`.
- Decorators constrain execution or expected outcomes: `add_test_categories(['libc++'])`, `expectedFailureAll(oslist=['windows'], bugnumber='llvm.org/pr24772')`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Some checks route through LLDB command interpreter text commands, so command success and emitted output are part of the control path.

## Dependencies
- Imports: `lldb`, `from lldbsuite.test.decorators`, `from lldbsuite.test.lldbtest`, `from lldbsuite.test`.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/python_api/value/change_values/libcxx/map` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).
- Uses `lldbutil` helpers for common launch, breakpoint, file, formatter, or stopped-thread operations.

## Risks
- Platform decorators indicate known portability boundaries; removing or changing them can expose unsupported OS, architecture, debug-info, or runtime behavior.
- Value-format assertions depend on compiler debug info, type formatters, and exact SBValue child layout.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `test`.
- Build signal is a successful LLDB API test-suite build of the local fixture before launch/attach.
- Assertions look for scenario-specific strings or state such as `Test change libc++ map values.`, `Test that we can change values of libc++ map.`, `There should be a thread stopped due to breakpoint condition`, `Got a valid frame.`, `Got correct value (12345)`.
