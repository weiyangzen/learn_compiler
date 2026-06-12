# Research: sources/llvm-project/lld/test/COFF/safeseh.s

## Purpose
Comprehensively tests SafeSEH load-config and relocation output with and without section garbage collection.

## Important APIs/Data Structures
`llvm-mc`, `lld-link -safeseh`, `-opt:noref`, `-opt:ref`, `-debug:dwarf`, `llvm-readobj --coff-basereloc --coff-load-config --file-headers`, `.sxdata`, and `__safe_se_handler_table`.

## Control Flow
The object is linked in no-GC, no-GC with DWARF debug, and GC modes. No-GC outputs must contain a relocated SafeSEH handler table; GC output must remove the unreferenced handler and mark the image as having no SEH.

## Dependencies
Uses i686 COFF SafeSEH sections, PE load-config generation, base relocation emission, and section GC.

## Integration Points
Connects exception-handler liveness, synthetic SafeSEH table symbols, and PE security metadata.

## Risks
Missing relocations break rebasing of the handler table; stale table entries after GC can point at discarded code.

## Test/Build Signals
FileCheck compares `CHECK-NOGC` and `CHECK-GC` load-config, base-reloc, DLL-characteristic, and SEH-table output.
