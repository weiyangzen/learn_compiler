# Research: sources/llvm-project/lldb/test/API/terminal/hidden_frame_markers/TestHiddenFrameMarkers.py

## Purpose
- Carries the LLDB API test described by its module docstring: "Test that hidden frames are delimited with markers."

## Important APIs/Data Structures
- `HiddenFrameMarkerTest` derives from `TestBase` and defines test entry points `test_hidden_frame_markers`, `test_nested_hidden_frame_markers`, `test_deactivated_hidden_frame_markers`.
- Important API calls and harness hooks seen in the file include `expectedFailureWindows`, `self.build`, `lldbutil.run_to_source_breakpoint`, `self.expect`, `self.runCmd`, `lldb.SBFileSpec`.
- Decorators constrain execution or expected outcomes: `unicode_test`, `expectedFailureWindows(bugnumber='https://github.com/llvm/llvm-project/issues/191459')`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Runtime flow depends on launching or attaching to an inferior, stopping at a breakpoint/watchpoint/event, and validating state through SB API or DAP responses before continuing or exiting.
- Some checks route through LLDB command interpreter text commands, so command success and emitted output are part of the control path.

## Dependencies
- Imports: `lldb`, `from lldbsuite.test.decorators`, `from lldbsuite.test.lldbtest`, `from lldbsuite.test`.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/terminal/hidden_frame_markers` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).
- Uses `lldbutil` helpers for common launch, breakpoint, file, formatter, or stopped-thread operations.

## Risks
- Platform decorators indicate known portability boundaries; removing or changing them can expose unsupported OS, architecture, debug-info, or runtime behavior.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `test_hidden_frame_markers`, `test_nested_hidden_frame_markers`, `test_deactivated_hidden_frame_markers`.
- Build signal is a successful LLDB API test-suite build of the local fixture before launch/attach.
- Assertions look for scenario-specific strings or state such as `Test that hidden frames are delimited with markers.`, `Test that hidden frame markers are rendered in backtraces`, `Test that nested hidden frame markers are rendered in backtraces`, `settings set mark-hidden-frames 0`, `* frame #0:`, `﹉ frame #2:`.
