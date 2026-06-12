# Research: sources/llvm-project/lldb/test/API/symbol_ondemand/breakpoint_source_regex/TestSourceTextRegexBreakpoint.py

## Purpose
- Carries the LLDB API test described by its module docstring: "Test source text regex breakpoint hydrates module debug info in symbol on-demand mode."

## Important APIs/Data Structures
- `TestSourceTextRegexBreakpoint` derives from `TestBase` and defines test entry points `test_with_run_command`.
- Important API calls and harness hooks seen in the file include `self.build`, `self.runCmd`, `lldbutil.run_break_set_by_source_regexp`, `self.expect`, `frame.GetLineEntry().GetFileSpec().GetFilename`, `frame.GetLineEntry().GetLine`, `frame.GetLineEntry().GetFileSpec`, `frame.GetLineEntry`.
- Decorators constrain execution or expected outcomes: `skipIfWindows`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Some checks route through LLDB command interpreter text commands, so command success and emitted output are part of the control path.

## Dependencies
- Imports: `lldb`, `from lldbsuite.test.decorators`, `from lldbsuite.test.lldbtest`, `from lldbsuite.test`.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/symbol_ondemand/breakpoint_source_regex` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).
- Uses `lldbutil` helpers for common launch, breakpoint, file, formatter, or stopped-thread operations.

## Risks
- Platform decorators indicate known portability boundaries; removing or changing them can expose unsupported OS, architecture, debug-info, or runtime behavior.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `test_with_run_command`.
- Build signal is a successful LLDB API test-suite build of the local fixture before launch/attach.
- Assertions look for scenario-specific strings or state such as `Test source text regex breakpoint hydrates module debug info in symbol on-demand mode.`, `settings set symbols.load-on-demand true`, `thread list`, `stop reason = breakpoint`.
