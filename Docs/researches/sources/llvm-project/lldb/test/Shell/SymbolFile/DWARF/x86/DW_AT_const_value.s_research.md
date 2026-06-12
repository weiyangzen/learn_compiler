# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/DW_AT_const_value.s

## Purpose
This assembly regression test checks LLDB's handling of `DW_AT_const_value` for a constant variable whose debug expression/value must be printed as a normal target variable.

## Important APIs/Data Structures
The file contains hand-authored DWARF for a constant, integer/base types, and related compile-unit metadata. It is a reduced reproducer for ValueObjectVariable paths where the DWARF expression owns the constant data.

## Control Flow
The test assembles the object with `llvm-mc`, invokes LLDB on it, requests the constant variable, and validates the textual result with FileCheck.

## Dependencies
It requires x86 assembly support, LLDB's DWARF parser and variable printer, and FileCheck.

## Integration Points
The test targets SymbolFileDWARF variable materialization, `DW_AT_const_value` decoding, and expression-evaluation plumbing for values that are not stored at a runtime address.

## Risks
The hand-written DWARF preserves specific DIE offsets and forms, making it brittle if edited casually. Output formatting for constants can also change independent of parsing correctness.

## Test and Build Signals
The expected signal is that LLDB prints the named constant with the correct type/value rather than reporting no location or trying to read memory.
