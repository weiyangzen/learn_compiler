# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/debugger/dbgeng/symbols.py

## Purpose
This file wraps dbgeng's `IDebugSymbols5` interface for symbol lookup, source-line lookup, module enumeration, scope management, and inline-context-aware names and lines.

## Important APIs/Data Structures
Enums mirror dbgeng flags: `SymbolOptionFlags`, `ScopeGroupFlags`, `DebugModuleNames`, `DebugModuleFlags`, and `SymTags`. ctypes structures include `DEBUG_MODULE_PARAMETERS`, `DEBUG_MODULE_AND_ID`, and `DEBUG_SYMBOL_ENTRY`. Namedtuples `SymbolId`, `SymbolEntry`, and `DebugModuleParams` provide Python views. `Symbols` wraps the COM interface.

## Control Flow
Methods call vtable functions with ctypes buffers, often first querying needed buffer sizes and then fetching strings or records. Higher-level helpers enumerate executable-module symbols, filter functions, enumerate modules, find the executable module, and resolve module names.

## Dependencies
It depends on `collections.namedtuple`, `ctypes`, `enum`, `functools.reduce`, `functools.partial`, local `symgroup`, and local `utils`.

## Integration Points
`client.Client` constructs `Symbols`. `setup.py` uses it to enable line symbols, find `main`, and set local function breakpoints. `probe_process.Frame` uses it for scope, function, and source-line information. `DbgEng.evaluate_expression` uses scope-frame methods around evaluation.

## Risks
Manual COM signatures and fixed 256/1024 byte buffers are fragile. `get_all_modules` appends a module record even when the terminating `E_EINVAL` occurs, which may include stale data. String handling is ASCII-only.

## Test/Build Signals
Signals are successful `GetOffsetByName` for `module!main`, nonempty source-line lookups after `SYMOPT_LOAD_LINES`, function enumeration, and correct executable module detection.
