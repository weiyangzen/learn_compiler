# Research: sources/llvm-project/lldb/test/API/functionalities/postmortem/minidump-new/linux-x86_64.cpp

## Purpose
This C++ fixture creates the x86_64 Linux minidump executable with predictable crash and non-crash call stacks for MinidumpNew tests. The file has 12 source lines and belongs to the focused `group_006165` LLDB functionality/postmortem subset.

## Important APIs/data structures
Functions detected include crash, _start, InstallBreakpad.

## Control Flow
The executable fixture runs from `main`, reaches deliberate breakpoint/crash/stop points, and exposes deterministic stack, register, pointer, or variable state for the adjacent Python tests. Calls and globals are intentionally simple so LLDB behavior, not application logic, is the variable under test.

## Dependencies
This file depends on core/minidump loading support, C/C++ compiler and platform ABI. It is intentionally coupled to the path-local LLDB API test layout and generated build artifacts.

## Integration Points
Integration point: the LLDB API test runner discovers the Python test, Makefile, script, or YAML fixture by directory convention and uses build artifacts from the same test directory.

## Risks
Compiler optimization, ABI, debug-info format, and line-number changes can alter the debugger-visible state that the tests assert.

## test/build signals
Build success plus stable LLDB breakpoints/registers/stack frames are the key signals.
