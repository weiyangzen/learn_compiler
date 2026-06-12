# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/childless-compile-unit.s

## Purpose
This malformed-DWARF test ensures LLDB does not crash when a compile-unit abbreviation declares `DW_CHILDREN_no` but the unit still contains an end-of-children marker.

## Important APIs/Data Structures
The assembly defines a simple compile unit with producer, language, name, and comp_dir attributes, followed by a bogus zero byte marked as an end-of-children marker.

## Control Flow
`llvm-mc` assembles the object, and `lldb-test symbols %t.o` parses it without a FileCheck output requirement.

## Dependencies
It depends on x86_64 Linux assembly and `lldb-test`.

## Integration Points
The file exercises defensive DIE iteration and compile-unit parsing in SymbolFileDWARF.

## Risks
Parser loops that trust only child flags or only terminator bytes can desynchronize on malformed input. The test checks robustness rather than rich output.

## Test and Build Signals
Success is command completion without crash or fatal parse failure.
