# Research: sources/llvm-project/lldb/test/Shell/Breakpoint/Inputs/split-dwarf5-debug-stroffsets-main.yaml

## Purpose
Provides an ELF/DWARF v5 fixture with string-offset tables for split-DWARF breakpoint tests. It is part of the LLDB shell-test corpus and has 70 source line(s), so its value is in preserving a precise debugger scenario rather than implementing reusable product logic.

## Important APIs/Data Structures
YAML object kind: `ELF`. Key records include sections/names none found and type tags `ET_EXEC`, `SHT_PROGBITS`.

## Control Flow
`yaml2obj` materializes the described object or minidump records; LLDB then consumes the resulting binary as a target, module, or core file and exposes parsed state through commands.

## Dependencies
LLVM `yaml2obj` schema support for ELF, Mach-O, COFF, or minidump documents.

## Integration Points
Integrates with breakpoint and split-DWARF debug-info tests that need deterministic object content.

## Risks
Small address, size, alignment, UUID, or section-name changes can invalidate exact `FileCheck` expectations or alter LLDB plugin selection.

## Test and Build Signals
No direct `RUN` line is present; validation is indirect through tests that include or build this fixture.
