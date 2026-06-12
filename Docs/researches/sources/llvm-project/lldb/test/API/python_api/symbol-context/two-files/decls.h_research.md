# Research: sources/llvm-project/lldb/test/API/python_api/symbol-context/two-files/decls.h

## Purpose
- This debuggee source fixture belongs to the requested subset for symbol context lookup across multiple compile units.
- It provides direct LLDB API assertions, a helper provider, build wiring, or an executable/object fixture consumed by adjacent tests.
- Scope note: this report is based only on `sources/llvm-project/lldb/test/API/python_api/symbol-context/two-files/decls.h` from the supplied file list.

## Important APIs/Data Structures
- Defines type `struct1`.
- Defines type `struct2`.

## Control Flow
- There is no runtime control flow beyond declarations in this file.

## Dependencies
- Requires the compiler/build path selected by the directory Makefile or LLDB harness.

## Integration Points
- Paired with Python API tests or Makefiles in the same listed directory; LLDB uses its debug info, symbols, sections, and runtime stop points as observable state.

## Risks
- Small fixture with low standalone complexity.

## Test and Build Signals
- 11 source lines; functions: none.
