# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/scripted_bkpt/was_hit/bkpt_resolver.py

## Purpose
- This Python helper module supports LLDB breakpoint functionality coverage for was hit by providing scripted breakpoint resolver or callback logic loaded by a neighboring test.
- It defines resolver/callback classes `FacadeExample` that LLDB instantiates through Python plugin hooks.
- Its callback contract centers on `__callback__`, `get_short_help`, `was_hit`, `get_location_description`.

## Important APIs/Data Structures
- Imports: `import lldb`.
- Classes: `FacadeExample`.
- Helper/callback methods: `get_short_help`, `was_hit`, `get_location_description`.
- Scripted breakpoint hook methods visible in this file: `__callback__`, `get_location_description`, `get_short_help`, `was_hit`.
- LLDB/SB API surface includes `lldb.LLDB_INVALID_BREAK_ID`, `lldb.SBExpressionOptions`, `lldb.eSymbolTypeCode`, `self.base_sym`, `self.bkpt`, `self.cur_facade_loc`, `self.extra_args`, `self.facade_locs`, `self.facade_locs_desc`, `self.loc_to_miss`, `self.num_locs`, `self.sym_name`.

## Control Flow
- LLDB constructs the resolver/callback object, passing breakpoint and extra-argument structured data into `__init__` where applicable.
- `__callback__` receives symbol contexts during resolver search and decides whether or where to add breakpoint locations.
- `was_hit` emulates or filters facade breakpoint hits when the scripted resolver chooses a nonstandard stop location.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.

## Risks
- Process/thread scheduling and stop ordering can be timing-sensitive.
- Scripted breakpoint callbacks depend on exact LLDB Python callback signatures and `SBStructuredData` argument shapes.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Pass/fail signal is indirect: neighboring tests must successfully import this module and observe expected scripted breakpoint binding/hit behavior.
