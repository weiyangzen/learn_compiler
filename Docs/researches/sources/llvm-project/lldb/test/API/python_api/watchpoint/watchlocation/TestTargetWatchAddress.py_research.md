# Research: sources/llvm-project/lldb/test/API/python_api/watchpoint/watchlocation/TestTargetWatchAddress.py

## Purpose
- Carries the LLDB API test described by its module docstring: "Use lldb Python SBtarget.WatchpointCreateByAddress() API to create a watchpoint for write of '*g_char_ptr'."
- The test surface is watchpoint/watch-location behavior, including creation, iteration, access type, ignore count, or conditions depending on the class methods.

## Important APIs/Data Structures
- `TargetWatchpointCreateByAddressPITestCase` derives from `TestBase` and defines test entry points `test_watch_create_by_address`, `test_watch_address`, `test_watch_address_with_invalid_watch_size`; helper/setup methods include `setUp`.
- Important API calls and harness hooks seen in the file include `self.build`, `self.dbg.CreateTarget`, `target.BreakpointCreateByLocation`, `target.LaunchSimple`, `target.GetProcess`, `lldbutil.get_stopped_thread`, `thread.GetFrameAtIndex`, `frame0.FindValue`, `value.CreateValueFromAddress`, `lldb.SBError`, `lldb.SBWatchpointOptions`, `wp_opts.SetWatchpointTypeWrite`, `target.WatchpointCreateByAddress`, `self.expect`.
- Decorators constrain execution or expected outcomes: `skipIf(oslist=['windows'], archs=['x86_64'], bugnumber='github.com/llvm/llvm-project/issues/144777')`, `skipIf(archs=['mips', 'mipsel', 'mips64', 'mips64el'])`, `skipIf(archs=['s390x'])`, `skipIf(oslist=['windows'], archs=['x86_64'], bugnumber='github.com/llvm/llvm-project/issues/142196')`, `skipIfTargetDoesNotSupportThreads()`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Runtime flow depends on launching or attaching to an inferior, stopping at a breakpoint/watchpoint/event, and validating state through SB API or DAP responses before continuing or exiting.
- Some checks route through LLDB command interpreter text commands, so command success and emitted output are part of the control path.

## Dependencies
- Imports: `lldb`, `from lldbsuite.test.decorators`, `from lldbsuite.test.lldbtest`, `from lldbsuite.test`.
- Uses `line_number(...)` markers in adjacent C/C++ fixtures, so comments in those files are part of the test contract.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/python_api/watchpoint/watchlocation` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).
- Uses `lldbutil` helpers for common launch, breakpoint, file, formatter, or stopped-thread operations.

## Risks
- Platform decorators indicate known portability boundaries; removing or changing them can expose unsupported OS, architecture, debug-info, or runtime behavior.
- Value-format assertions depend on compiler debug info, type formatters, and exact SBValue child layout.
- Watchpoint behavior depends on hardware watchpoint availability and target architecture support.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `test_watch_create_by_address`, `test_watch_address`, `test_watch_address_with_invalid_watch_size`.
- Build signal is a successful LLDB API test-suite build of the local fixture before launch/attach.
- Assertions look for scenario-specific strings or state such as `Exercise SBTarget.WatchpointCreateByAddress() API to set a watchpoint.`, `Successfully found the pointer and set a watchpoint`, `The thread stopped due to watchpoint`, `Setting one of the watchpoint resources failed`.
