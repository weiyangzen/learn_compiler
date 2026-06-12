# Research: sources/llvm-project/lldb/unittests/SymbolFile/NativePDB/PdbFPOProgramToDWARFExpressionTests.cpp

## Purpose
This file tests translation of PDB FPO stack-frame programs into DWARF expressions. It covers valid stack/register assignment programs and invalid syntax, unsupported operations, unresolved register references, and cyclic dependencies.

## Important APIs/Data Structures
The key API is `TranslateFPOProgramToDWARFExpression`. Test helpers use `StreamBuffer`, `ArchSpec`, `DataExtractor`, LLVM `DWARFExpression`, and `printDwarfExpression` to compare generated DWARF bytecode through a textual representation.

## Control Flow
`CheckValidProgramTranslation` translates an FPO program for x86, prints the resulting DWARF expression, and compares it to the expected string. `CheckInvalidProgramTranslation` translates with an MSVC i686 architecture and asserts both failure and an empty output stream. Individual tests pass concise postfix FPO snippets for assignments, arithmetic, masking, dependency chains, bad operators, missing target registers, and cycles.

## Dependencies
Dependencies include the NativePDB symbol-file plugin translation header, LLDB utility streams, architecture utilities, LLVM DWARF expression printing, and gtest.

## Integration Points
The tests protect stack unwinding and frame-base reconstruction for NativePDB debug sessions. Correct translation is required for LLDB to interpret PDB frame pointer omission metadata through the DWARF expression evaluator.

## Risks
String-based DWARF-expression comparison is sensitive to LLVM printer output changes. Cyclic dependency detection must stay strict; otherwise invalid FPO programs could generate nonsensical expressions or recurse indefinitely.

## Test/Build Signals
Signals are exact expected DWARF expression strings for valid programs and false/empty output for invalid programs. Failures identify translation semantic drift or validation gaps.
