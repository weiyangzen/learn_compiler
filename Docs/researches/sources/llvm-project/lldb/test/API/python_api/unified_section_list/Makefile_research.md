# Research: sources/llvm-project/lldb/test/API/python_api/unified_section_list/Makefile

## Purpose
- This Makefile build fixture belongs to the requested subset for split-debug unified section-list build fixture.
- It provides direct LLDB API assertions, a helper provider, build wiring, or an executable/object fixture consumed by adjacent tests.
- Scope note: this report is based only on `sources/llvm-project/lldb/test/API/python_api/unified_section_list/Makefile` from the supplied file list.

## Important APIs/Data Structures
- Build variable `CXX_SOURCES` is defined.
- Build variable `SPLIT_DEBUG_SYMBOLS` is defined.
- Includes `Makefile.rules` for shared LLDB test rules.

## Control Flow
- Declares source inputs/options, then delegates compilation, debug-info behavior, and artifact naming to the included LLDB test rules.

## Dependencies
- Shared rule dependency: `Makefile.rules`.
- Raw content: `CXX_SOURCES := main.cpp

SPLIT_DEBUG_SYMBOLS := YES

include Makefile.rules`.

## Integration Points
- Consumed by LLDB API tests in the same directory via `self.build()`.
- Source variables connect Python tests to their C/C++/Objective-C fixtures.

## Risks
- Split debug symbols affect section/module lookup expectations.

## Test and Build Signals
- Defines 2 build variable(s) over 5 lines.
- Success is signaled indirectly when the paired LLDB API test builds/runs the fixture.
