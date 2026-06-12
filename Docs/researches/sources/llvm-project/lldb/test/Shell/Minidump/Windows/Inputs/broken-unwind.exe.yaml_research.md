# Research: sources/llvm-project/lldb/test/Shell/Minidump/Windows/Inputs/broken-unwind.exe.yaml

## Purpose
COFF executable companion for the broken-unwind minidump. It is part of the LLDB shell-test corpus and has 87 source line(s), so its value is in preserving a precise debugger scenario rather than implementing reusable product logic.

## Important APIs/Data Structures
YAML object kind: `COFF`. Key records include sections/names none found and type tags none found.

## Control Flow
`yaml2obj` materializes the described object or minidump records; LLDB then consumes the resulting binary as a target, module, or core file and exposes parsed state through commands.

## Dependencies
LLVM `yaml2obj` schema support for ELF, Mach-O, COFF, or minidump documents.

## Integration Points
Integrates with LLDB ProcessMinidump/core-file loading, register contexts, module lists, memory-region queries, and unwind paths.

## Risks
Small address, size, alignment, UUID, or section-name changes can invalidate exact `FileCheck` expectations or alter LLDB plugin selection. Windows/COFF fixtures are sensitive to target triples, unwind metadata, and platform-specific availability. Minidump fixtures are intentionally synthetic; malformed stream relationships may test an edge case but can also become stale as loader validation tightens.

## Test and Build Signals
No direct `RUN` line is present; validation is indirect through tests that include or build this fixture.
