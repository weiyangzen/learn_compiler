# Research: sources/llvm-project/lldb/test/API/functionalities/param_entry_vals/basic_entry_values/main.cpp

## Purpose
This C++ fixture is the core program for DWARF entry-value testing. It deliberately overwrites live arguments, uses tail calls and inlining, and embeds FileCheck directives proving that LLDB reconstructs original parameter values from `DW_OP_entry_value`. The file has 204 source lines and belongs to the focused `group_006165` LLDB functionality/postmortem subset.

## Important APIs/data structures
Functions detected include use, func1, func2, func3, func4_amb, func5_amb, func6, func7, func8_inlined, func9_inlined, func10, func11_tailcalled, func12, func13, func14, add_vtable. Data structures include S1, StructPassedViaPointerToTemporaryCopy, larger. Globals/fixtures include dummy, global. Compiler attributes include optnone, noinline, always_inline, noinline, disable_tail_calls, disable_tail_calls, which are part of the test contract. Breakpoint/FileCheck marker comments include Test evaluation of "DW_OP_constu" in the parent frame., Test evaluation of "DW_OP_fbreg -24, DW_OP_deref" in the parent frame., slot set up by the caller for a StructPassedViaPointerToTemporaryCopy..

## Control Flow
The executable fixture runs from `main`, reaches deliberate breakpoint/crash/stop points, and exposes deterministic stack, register, pointer, or variable state for the adjacent Python tests. Calls and globals are intentionally simple so LLDB behavior, not application logic, is the variable under test.

## Dependencies
This file depends on LLDB Python API / command interpreter, FileCheck-style embedded expectations, C/C++ compiler and platform ABI. It is intentionally coupled to the path-local LLDB API test layout and generated build artifacts.

## Integration Points
Integration point: the LLDB API test runner discovers the Python test, Makefile, script, or YAML fixture by directory convention and uses build artifacts from the same test directory. Referenced listed files: `sources/llvm-project/lldb/test/API/functionalities/postmortem/elf-core/thread_crash/main.cpp`, `sources/llvm-project/lldb/test/API/functionalities/postmortem/elf-core/main.c`.

## Risks
Compiler optimization, ABI, debug-info format, and line-number changes can alter the debugger-visible state that the tests assert.

## test/build signals
Build success plus stable LLDB breakpoints/registers/stack frames are the key signals.
