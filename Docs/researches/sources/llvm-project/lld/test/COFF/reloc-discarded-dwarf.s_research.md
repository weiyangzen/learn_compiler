# Research: sources/llvm-project/lld/test/COFF/reloc-discarded-dwarf.s

## Purpose
Ensures relocations in DWARF debug sections against symbols from discarded sections do not make the COFF link fail.

## Important APIs/Data Structures
`llvm-mc`, `lld-link -debug`, COMDAT/discarded sections, and DWARF debug relocations in COFF.

## Control Flow
Two copies of the same object are assembled so duplicate/discarded sections arise. The link with debug info is expected to complete successfully without extra checks.

## Dependencies
Depends on x86_64 COFF COMDAT selection, DWARF debug-section handling, and relocation filtering for non-loadable debug data.

## Integration Points
Covers the interaction between section garbage/discard behavior and debug relocation application.

## Risks
Treating debug relocations like live code/data relocations can reject valid debug builds with duplicate COMDATs.

## Test/Build Signals
Successful `lld-link -entry:main -debug` execution is the test signal.
