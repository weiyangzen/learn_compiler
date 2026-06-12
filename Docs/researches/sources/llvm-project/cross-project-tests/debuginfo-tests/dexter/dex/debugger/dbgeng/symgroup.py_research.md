# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/debugger/dbgeng/symgroup.py

## Purpose
This file wraps dbgeng's `IDebugSymbolGroup2` interface for reading local and argument symbols in the current scope.

## Important APIs/Data Structures
`Symbol` is a namedtuple with `num`, `name`, `type`, and `value`. `IDebugSymbolGroup2` and `IDebugSymbolGroup2Vtbl` define ctypes COM layout. `SymbolGroup` wraps a symbol group pointer and exposes symbol count, name, type name, value text, single-symbol, and all-symbol accessors.

## Control Flow
Methods call vtable functions into fixed-size buffers and decode ASCII strings. `get_symbol` combines name, type, and value for an index. `get_all_symbols` iterates from zero to `GetNumberSymbols() - 1`.

## Dependencies
It depends on `collections.namedtuple`, `ctypes`, `functools.partial`, and local `utils`.

## Integration Points
`symbols.Symbols.GetScopeSymbolGroup2` returns this wrapper. `probe_process.Frame` stores a `symgroup` for each valid scope.

## Risks
Fixed 256 byte buffers may truncate long names, types, or values. `GetSymbolValueText(..., handleserror=True)` can suppress errors by returning `None`, but other callers raise through `aborter`.

## Test/Build Signals
Signals are nonzero symbol counts and correctly decoded symbol names/types/values for a frame scope on Windows.
