# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/serialize/resolver.py

## Purpose
- This Python helper module supports LLDB breakpoint functionality coverage for serialize by providing scripted breakpoint resolver or callback logic loaded by a neighboring test.
- It defines resolver/callback classes `Resolver` that LLDB instantiates through Python plugin hooks.
- Its callback contract centers on `__callback__`, `get_short_help`.

## Important APIs/Data Structures
- Imports: `import lldb`, `import side_effect`.
- Classes: `Resolver`.
- Helper/callback methods: `get_short_help`.
- Scripted breakpoint hook methods visible in this file: `__callback__`, `get_short_help`.
- LLDB/SB API surface includes `self.bkpt`.

## Control Flow
- LLDB constructs the resolver/callback object, passing breakpoint and extra-argument structured data into `__init__` where applicable.
- `__callback__` receives symbol contexts during resolver search and decides whether or where to add breakpoint locations.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.
- Imports local `side_effect.py`, making import timing part of the resolver serialization fixture.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.

## Risks
- Scripted breakpoint callbacks depend on exact LLDB Python callback signatures and `SBStructuredData` argument shapes.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Pass/fail signal is indirect: neighboring tests must successfully import this module and observe expected scripted breakpoint binding/hit behavior.
