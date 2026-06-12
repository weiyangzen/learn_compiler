# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/scripted_bkpt/overrides_resolver/bkpt_resolver.py

## Purpose
- This Python helper module supports LLDB breakpoint functionality coverage for overrides resolver by providing scripted breakpoint resolver or callback logic loaded by a neighboring test.
- It defines resolver/callback classes `OverrideExample`, `TrivialExample` that LLDB instantiates through Python plugin hooks.
- Its callback contract centers on `__callback__`, `get_short_help`, `set_breakpoint`, `overrides_resolver`, `__callback__`, `get_short_help`, `set_breakpoint`, `overrides_resolver`.

## Important APIs/Data Structures
- Imports: `import lldb`.
- Classes: `OverrideExample`, `TrivialExample`.
- Helper/callback methods: `get_short_help`, `set_breakpoint`, `overrides_resolver`, `get_short_help`, `set_breakpoint`, `overrides_resolver`.
- Scripted breakpoint hook methods visible in this file: `__callback__`, `get_short_help`, `overrides_resolver`, `set_breakpoint`.
- LLDB/SB API surface includes `lldb.SBBreakpoint`, `lldb.SBStream`, `lldb.SBStructuredData`, `lldb.SBSymbolContext`, `lldb.SBTarget`, `self.alternate_loc`, `self.bkpt`, `self.extra_args`, `self.set_bkpt`.

## Control Flow
- LLDB constructs the resolver/callback object, passing breakpoint and extra-argument structured data into `__init__` where applicable.
- `__callback__` receives symbol contexts during resolver search and decides whether or where to add breakpoint locations.
- `set_breakpoint` centralizes the address/name/file-line binding used by the scripted breakpoint class.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.

## Risks
- Scripted breakpoint callbacks depend on exact LLDB Python callback signatures and `SBStructuredData` argument shapes.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Pass/fail signal is indirect: neighboring tests must successfully import this module and observe expected scripted breakpoint binding/hit behavior.
