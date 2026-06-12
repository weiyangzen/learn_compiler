# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/scripted_bkpt/resolver.py

## Purpose
- This Python helper module supports LLDB breakpoint functionality coverage for scripted bkpt by providing scripted breakpoint resolver or callback logic loaded by a neighboring test.
- It defines resolver/callback classes `Resolver`, `ResolverModuleDepth`, `ResolverCUDepth`, `ResolverFuncDepth`, `ResolverBadDepth` that LLDB instantiates through Python plugin hooks.
- Its callback contract centers on `__callback__`, `get_short_help`, `__get_depth__`, `__callback__`, `__get_depth__`, `__callback__`, `__get_depth__`, `__callback__`, `__get_depth__`, `__callback__`.

## Important APIs/Data Structures
- Imports: `import lldb`.
- Classes: `Resolver`, `ResolverModuleDepth`, `ResolverCUDepth`, `ResolverFuncDepth`, `ResolverBadDepth`.
- Helper/callback methods: `get_short_help`.
- Scripted breakpoint hook methods visible in this file: `__callback__`, `__get_depth__`, `get_short_help`.
- LLDB/SB API surface includes `lldb.eSearchDepthCompUnit`, `lldb.eSearchDepthFunction`, `lldb.eSearchDepthModule`, `lldb.eSymbolTypeCode`, `lldb.kLastSearchDepthKind`, `self.bkpt`, `self.extra_args`.

## Control Flow
- LLDB constructs the resolver/callback object, passing breakpoint and extra-argument structured data into `__init__` where applicable.
- `__callback__` receives symbol contexts during resolver search and decides whether or where to add breakpoint locations.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.

## Risks
- Scripted breakpoint callbacks depend on exact LLDB Python callback signatures and `SBStructuredData` argument shapes.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Pass/fail signal is indirect: neighboring tests must successfully import this module and observe expected scripted breakpoint binding/hit behavior.
