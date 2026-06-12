# Research: sources/llvm-project/lldb/test/API/python_api/symbol-context/two-files/Makefile

## Purpose
- This Makefile build fixture belongs to the requested subset for symbol context lookup across multiple compile units.
- It provides direct LLDB API assertions, a helper provider, build wiring, or an executable/object fixture consumed by adjacent tests.
- Scope note: this report is based only on `sources/llvm-project/lldb/test/API/python_api/symbol-context/two-files/Makefile` from the supplied file list.

## Important APIs/Data Structures
- Build variable `CXX_SOURCES` is defined.
- Includes `Makefile.rules` for shared LLDB test rules.

## Control Flow
- Declares source inputs/options, then delegates compilation, debug-info behavior, and artifact naming to the included LLDB test rules.

## Dependencies
- Shared rule dependency: `Makefile.rules`.
- Raw content: `CXX_SOURCES := file1.cpp file2.cpp

include Makefile.rules`.

## Integration Points
- Consumed by LLDB API tests in the same directory via `self.build()`.
- Source variables connect Python tests to their C/C++/Objective-C fixtures.

## Risks
- Minimal logic; main risk is stale build variables drifting from Python test expectations.

## Test and Build Signals
- Defines 1 build variable(s) over 3 lines.
- Success is signaled indirectly when the paired LLDB API test builds/runs the fixture.
