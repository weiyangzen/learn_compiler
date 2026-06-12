# Research: sources/llvm-project/lld/test/COFF/reloc-undefined-weak.s

## Purpose
Ensures unresolved weak symbols do not receive base-relocation entries in a MinGW link with symbol wrapping.

## Important APIs/Data Structures
`split-file`, `llvm-mc`, `lld-link -lldmingw`, `-wrap`, import libraries, `llvm-readobj --coff-basereloc`, weak symbols, and pseudo relocation list symbols.

## Control Flow
The test builds a DLL import library exporting `foo`, links an executable that stores a reference to weak `__real_foo`, and reads sections, imports, symbols, and base relocations. The relocation table must not contain an entry for the weak unresolved data slot.

## Dependencies
Depends on MinGW weak symbol semantics, import library generation, wrapping aliases, base relocation emission, and debug symbol tables.

## Integration Points
Covers the interaction between weak undefined resolution and PE base relocation generation.

## Risks
Emitting relocations for absent weak targets can produce invalid runtime fixups or accidental dependencies on the imported DLL.

## Test/Build Signals
FileCheck binds `.data` and `ref_foo` addresses and asserts the corresponding base-reloc address is absent.
