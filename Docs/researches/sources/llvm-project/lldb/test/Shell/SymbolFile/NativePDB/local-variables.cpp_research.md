# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/local-variables.cpp

## Purpose
Live NativePDB stepping test for function parameters and locals across source lines.

## Important APIs/Data Structures
Defines `Function(int Param1, char Param2)` with locals `Local1` and `Local2`, and `main` with `SomeLocal`. LLDB expressions query each parameter/local at specific stops.

## Control Flow
The `%build` wrapper creates an executable, LLDB sources `Inputs/local-variables.lldbinit`, breaks in `main`, runs with arguments, steps into `Function`, evaluates variables, and dumps the clang AST.

## Dependencies
Requires `target-windows`, `%build`, LLDB, FileCheck, and the companion command script. It depends on Windows PDB line tables and local variable records.

## Integration Points
Connects NativePDB local variable parsing to live process control, expression evaluation, stepping, source presentation, and AST reconstruction.

## Risks
Line-number shifts, optimizer changes, or altered argument count can disturb the expected stop locations and variable values. AST dump ordering can also be sensitive to reader behavior.

## Test/Build Signals
Passing output shows expected stops, values for `argc`, `SomeLocal`, `Param1`, `Param2`, `Local1`, `Local2`, process exit status 18, and expected AST declarations. Local directives include: // REQUIRES: target-windows; // RUN: %build -o %t.exe -- %s; // RUN: %lldb -f %t.exe -s \; // RUN:     %p/Inputs/local-variables.lldbinit 2>&1 | FileCheck %s The file contains 135 CHECK-related assertion line(s).
