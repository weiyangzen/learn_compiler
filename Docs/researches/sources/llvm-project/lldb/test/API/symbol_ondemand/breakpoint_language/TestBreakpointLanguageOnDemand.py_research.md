# Research: sources/llvm-project/lldb/test/API/symbol_ondemand/breakpoint_language/TestBreakpointLanguageOnDemand.py

## Purpose
- Carries the LLDB API test described by its module docstring: "Test that the language option for breakpoints works correctly with symbol load on-demand."

## Important APIs/Data Structures
- `TestBreakpointLanguage` derives from `TestBase` and defines test entry points `test_regex_breakpoint_language`, `test_by_name_breakpoint_language`; helper/setup methods include `check_location_file`.
- Important API calls and harness hooks seen in the file include `bp.GetLocationAtIndex`, `bp_loc.GetAddress`, `addr.GetCompileUnit`, `comp_unit.GetFileSpec().GetFilename`, `self.build`, `self.runCmd`, `lldb.SBError`, `self.dbg.CreateTarget`, `self.target.BreakpointCreateByRegex`, `self.target.BreakpointCreateByName`, `lldb.SBFileSpecList`, `cpp_bp.GetNumLocations`, `c_bp.GetNumLocations`, `objc_bp.GetNumLocations`.
- Decorators constrain execution or expected outcomes: `skipIfWindows`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Some checks route through LLDB command interpreter text commands, so command success and emitted output are part of the control path.

## Dependencies
- Imports: `lldb`, `from lldbsuite.test.decorators`, `from lldbsuite.test.lldbtest`, `lldbsuite.test.lldbutil`.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/symbol_ondemand/breakpoint_language` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).
- Uses `lldbutil` helpers for common launch, breakpoint, file, formatter, or stopped-thread operations.

## Risks
- Platform decorators indicate known portability boundaries; removing or changing them can expose unsupported OS, architecture, debug-info, or runtime behavior.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `test_regex_breakpoint_language`, `test_by_name_breakpoint_language`.
- Build signal is a successful LLDB API test-suite build of the local fixture before launch/attach.
- Assertions look for scenario-specific strings or state such as `Test that the language option for breakpoints works correctly with symbol load on-demand.`, `Test that the name regex breakpoint commands obey the language filter.`, `settings set symbols.load-on-demand true`, `Only one C++ symbol matches`, `Only one C symbol matches`, `No ObjC symbol matches`.
