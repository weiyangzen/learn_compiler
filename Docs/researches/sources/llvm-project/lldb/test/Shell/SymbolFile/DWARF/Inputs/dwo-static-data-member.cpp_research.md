# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/Inputs/dwo-static-data-member.cpp

## Purpose
This C++ fixture tests split-DWARF handling for a type with a static data member and a declared but undefined constructor.

## Important APIs/Data Structures
The key type is `NoCtor`, which declares `NoCtor()` and static member `i`. The definition `int NoCtor::i = 15` provides storage, and `main` returns that static member.

## Control Flow
`main` reads `NoCtor::i` and exits with status `15`. No object construction is needed, so the missing constructor definition is harmless.

## Dependencies
It depends on C++ debug info and test harness split-DWARF/DWO options. Static data-member debug information must connect the declaration inside the class with the out-of-class definition.

## Integration Points
It integrates with LLDB DWARF tests for DWO type completion, static member lookup, and expression evaluation involving class-scope static data.

## Risks
If the compiler omits unused constructor metadata or changes static member representation in split DWARF, the test's intended debug-info shape can change.

## Test and Build Signals
Successful use means LLDB can locate `NoCtor::i` through debug info and evaluate or display the value `15`.
