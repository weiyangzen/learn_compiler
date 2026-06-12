# Research: sources/llvm-project/lldb/test/API/python_api/value/linked_list/TestValueAPILinkedList.py

## Purpose
- Carries the LLDB API test described by its module docstring: "Test SBValue API linked_list_iter which treats the SBValue as a linked list and supports iteration till the end of list is reached."
- The test surface is SBValue and expression-value behavior, including reading, changing, formatting, or update semantics.

## Important APIs/Data Structures
- `ValueAsLinkedListTestCase` derives from `TestBase` and defines test entry points `test`; helper/setup methods include `setUp`.
- Important API calls and harness hooks seen in the file include `self.build`, `self.dbg.CreateTarget`, `target.BreakpointCreateByLocation`, `target.LaunchSimple`, `lldbutil.get_stopped_thread`, `thread.GetFrameAtIndex`, `frame0.FindVariable`, `lldbutil.ChildVisitingFormatter`, `process.GetState`, `t.GetChildMemberWithName('id').GetValue`, `val.GetChildMemberWithName('id').GetValue`, `val.GetValue`, `t.GetChildMemberWithName`, `val.GetChildMemberWithName`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Runtime flow depends on launching or attaching to an inferior, stopping at a breakpoint/watchpoint/event, and validating state through SB API or DAP responses before continuing or exiting.

## Dependencies
- Imports: `lldb`, `from lldbsuite.test.decorators`, `from lldbsuite.test.lldbtest`, `from lldbsuite.test`.
- Uses `line_number(...)` markers in adjacent C/C++ fixtures, so comments in those files are part of the test contract.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/python_api/value/linked_list` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).
- Uses `lldbutil` helpers for common launch, breakpoint, file, formatter, or stopped-thread operations.

## Risks
- Value-format assertions depend on compiler debug info, type formatters, and exact SBValue child layout.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `test`.
- Build signal is a successful LLDB API test-suite build of the local fixture before launch/attach.
- Assertions look for scenario-specific strings or state such as `There should be a thread stopped due to breakpoint condition`.
