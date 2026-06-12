# Research: sources/gcc/libstdc++-v3/python/libstdcxx/v6/__init__.py

## Purpose
Provides the public package entry point for libstdc++ v6 debugger support by exposing a printer-registration helper and conditionally enabling xmethods.

## Important APIs/Data Structures
- `gdb_has_xmethods()`: probes whether the current GDB Python environment supports `gdb.xmethod`.
- `register_libstdcxx_printers(obj)`: imports and registers pretty-printers, then conditionally imports and registers xmethods.

## Control Flow
The module first checks xmethod support with a guarded import. `register_libstdcxx_printers` always imports `.printers` and registers them for the provided object or objfile; only if `gdb_has_xmethods()` returns true does it import `.xmethods` and register those matchers as well.

## Dependencies
Depends on sibling modules `.printers` and `.xmethods`, and on GDB's Python API when xmethods are available.

## Integration Points
This is the stable import surface used by the generated `gdb.py` hook or by manual debugger initialization. It coordinates the two lower-level modules so callers need only make one registration call.

## Risks
Conditional importing keeps older GDB builds working, but also means xmethods can silently disappear on feature-poor environments. The function name shadows the imported function name from `.printers`, so readers must notice the local wrapper pattern.

## Test/Build Signals
Practical verification is whether `register_libstdcxx_printers` succeeds in both xmethod-capable and xmethod-incapable GDB environments. The file is also explicitly shipped by the Python packaging makefiles.
