# Research: sources/llvm-project/lldb/test/API/python_api/exprpath_synthetic/main.mm

## Purpose

This Objective-C++ inline-test fixture defines Objective-C container objects whose synthetic children are inspected for expression-path generation.

## Important APIs and Data Structures

Direct functions or declarations include `main`. Includes or imports: `vector`. Source markers include `//% v = self.frame().FindVariable("v"); v0 = v.GetChildAtIndex(0); s = lldb.SBStream(); v0.GetExpressionPath(s);`, `//% a = self.frame().FindVariable("a"); a1 = a.GetChildAtIndex(1); s = lldb.SBStream(); a1.GetExpressionPath(s);`.

## Control Flow

The fixture is compiled by the adjacent Makefile or inline-test machinery, then the Python test creates breakpoints by name, source regex, or line marker and inspects the stopped frame, symbol, type, variable, or memory state.

## Dependencies

It depends on the platform C/C++/Objective-C compiler, LLDB test macros such as `LLDB_DYLIB_EXPORT` or `LLDB_DYLIB_IMPORT` when present, standard library headers, and debug info emitted by the test harness.

## Integration Points

The file integrates with its neighboring Python test, which relies on exact function names, variable names, comments, and call structure to drive SB API assertions.

## Risks

Renaming functions, removing marker comments, optimizing away variables, or changing call depth can break breakpoint placement and frame or variable expectations even though the program still compiles.

## Test and Build Signals

Build success under the LLDB test harness is required. Runtime signals include hitting the expected breakpoint and exposing the expected variables, symbols, frames, or values through the SB API.
