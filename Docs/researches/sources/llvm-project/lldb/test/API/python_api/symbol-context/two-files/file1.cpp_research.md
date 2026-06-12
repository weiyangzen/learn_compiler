# Research: sources/llvm-project/lldb/test/API/python_api/symbol-context/two-files/file1.cpp

## Purpose
- This debuggee source fixture belongs to the requested subset for symbol context lookup across multiple compile units.
- It provides direct LLDB API assertions, a helper provider, build wiring, or an executable/object fixture consumed by adjacent tests.
- Scope note: this report is based only on `sources/llvm-project/lldb/test/API/python_api/symbol-context/two-files/file1.cpp` from the supplied file list.

## Important APIs/Data Structures
- Includes `decls.h`.
- Defines function `g`.
- Defines function `struct1::f`.
- Defines function `main`.

## Control Flow
- Runtime flow is intentionally small: the harness builds this fixture, runs or attaches to it, and LLDB inspects functions, types, globals, sections, or stops.

## Dependencies
- Header/library dependency `decls.h`.
- Requires the compiler/build path selected by the directory Makefile or LLDB harness.

## Integration Points
- Paired with Python API tests or Makefiles in the same listed directory; LLDB uses its debug info, symbols, sections, and runtime stop points as observable state.

## Risks
- No explicit breakpoint marker comment; tests may rely on symbol names or line numbers.

## Test and Build Signals
- 21 source lines; functions: `g`, `struct1::f`, `main`.
