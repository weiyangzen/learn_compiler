# Research: sources/llvm-project/lldb/test/API/python_api/value/addr_of_void_star/TestValueAPIAddressOfVoidStar.py

## Purpose
- Contains LLDB test case code for `TestValueAPIAddressOfVoidStar`, organized around `ValueAPIVoidStarTestCase`.
- The test surface is SBValue and expression-value behavior, including reading, changing, formatting, or update semantics.

## Important APIs/Data Structures
- `ValueAPIVoidStarTestCase` derives from `TestBase` and defines test entry points `test`.
- Important API calls and harness hooks seen in the file include `self.build`, `lldbutil.run_to_source_breakpoint`, `thread.GetFrameAtIndex`, `frame.FindVariable`, `lldb.SBFileSpec`, `var_val.GetError`, `expr_val.GetError`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Runtime flow depends on launching or attaching to an inferior, stopping at a breakpoint/watchpoint/event, and validating state through SB API or DAP responses before continuing or exiting.

## Dependencies
- Imports: `lldb`, `from lldbsuite.test.decorators`, `from lldbsuite.test.lldbtest`, `from lldbsuite.test`.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/python_api/value/addr_of_void_star` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).
- Uses `lldbutil` helpers for common launch, breakpoint, file, formatter, or stopped-thread operations.

## Risks
- Value-format assertions depend on compiler debug info, type formatters, and exact SBValue child layout.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `test`.
- Build signal is a successful LLDB API test-suite build of the local fixture before launch/attach.
