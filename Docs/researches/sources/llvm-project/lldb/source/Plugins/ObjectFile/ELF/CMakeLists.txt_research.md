# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/ELF/CMakeLists.txt

## Purpose
This CMake file builds LLDB's ELF object-file plugin.

## Important APIs/data structures
It defines `lldbPluginObjectFileELF` as a plugin library compiling `ELFHeader.cpp` and `ObjectFileELF.cpp`.

## Control flow
CMake compiles the shared ELF header/parser support with the main object-file implementation and links them into the object-file plugin set.

## Dependencies
The target links LLVM `BinaryFormat`, `Object`, and `Support`, plus LLDB `Core`, `Host`, `Symbol`, and `Target`.

## Integration points
`ELFHeader.cpp` provides parsing structures used by `ObjectFileELF.cpp`; the combined target registers the ELF reader with LLDB.

## Risks
The listed source subset includes `ELFHeader` but not `ObjectFileELF.cpp`, so parser changes must still be validated against the larger plugin implementation. Link dependencies must cover both low-level header parsing and full object-file behavior.

## Test/build signals
Build success produces the ELF object-file plugin. Tests should cover 32-bit and 64-bit ELF, endian variants, extended section counts, symbols, relocations, and dynamic entries.
