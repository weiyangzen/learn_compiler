# Research: sources/llvm-project/lldb/test/API/functionalities/postmortem/elf-core/fpr_sse.cpp

## Purpose
This C++ fixture initializes x87/SSE floating-point state so ELF core tests can validate LLDB's FPR and XMM register decoding. The file has 38 source lines and belongs to the focused `group_006165` LLDB functionality/postmortem subset.

## Important APIs/data structures
Functions detected include _start.

## Control Flow
The executable fixture runs from `main`, reaches deliberate breakpoint/crash/stop points, and exposes deterministic stack, register, pointer, or variable state for the adjacent Python tests. Calls and globals are intentionally simple so LLDB behavior, not application logic, is the variable under test.

## Dependencies
This file depends on C/C++ compiler and platform ABI. It is intentionally coupled to the path-local LLDB API test layout and generated build artifacts.

## Integration Points
Integration point: the LLDB API test runner discovers the Python test, Makefile, script, or YAML fixture by directory convention and uses build artifacts from the same test directory. Referenced listed files: `sources/llvm-project/lldb/test/API/functionalities/postmortem/elf-core/thread_crash/make-core.sh`.

## Risks
Compiler optimization, ABI, debug-info format, and line-number changes can alter the debugger-visible state that the tests assert.

## test/build signals
Build success plus stable LLDB breakpoints/registers/stack frames are the key signals.
