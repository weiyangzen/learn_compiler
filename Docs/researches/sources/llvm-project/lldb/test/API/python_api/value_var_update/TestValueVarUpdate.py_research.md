# Research: sources/llvm-project/lldb/test/API/python_api/value_var_update/TestValueVarUpdate.py

## Purpose
- Carries the LLDB API test described by its module docstring: "Test SBValue::GetValueDidChange"
- The test surface is SBValue and expression-value behavior, including reading, changing, formatting, or update semantics.

## Important APIs/Data Structures
- `ValueVarUpdateTestCase` derives from `TestBase` and defines test entry points `test_with_process_launch_api`.
- Important API calls and harness hooks seen in the file include `self.build`, `self.dbg.CreateTarget`, `target.BreakpointCreateBySourceRegex`, `self.runCmd`, `self.expect`, `self.frame().FindVariable`, `i.GetValueAsUnsigned`, `i.GetValueDidChange`, `c.GetChildAtIndex(1).GetValueDidChange`, `c.GetChildAtIndex(0).GetChildAtIndex(0).GetValueDidChange`, `lldb.SBFileSpec`, `c.GetChildAtIndex`, `c.GetChildAtIndex(0).GetChildAtIndex`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Some checks route through LLDB command interpreter text commands, so command success and emitted output are part of the control path.

## Dependencies
- Imports: `lldb`, `from lldbsuite.test.decorators`, `from lldbsuite.test.lldbtest`, `from lldbsuite.test`.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/python_api/value_var_update` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).
- Uses `lldbutil` helpers for common launch, breakpoint, file, formatter, or stopped-thread operations.

## Risks
- Value-format assertions depend on compiler debug info, type formatters, and exact SBValue child layout.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `test_with_process_launch_api`.
- Build signal is a successful LLDB API test-suite build of the local fixture before launch/attach.
- Assertions look for scenario-specific strings or state such as `thread list`, `frame variable`, `stop reason = breakpoint`.
