# Research: sources/llvm-project/lld/COFF/COFFLinkerContext.cpp

## Purpose

`COFFLinkerContext.cpp` initializes the global per-link state object for LLD's COFF backend. Its constructor wires together the driver, primary symbol table, fake LTO sections, and named timers used throughout a link.

## Important APIs and Data Structures

The file defines `COFFLinkerContext::COFFLinkerContext()`. It initializes `LinkerDriver`, `SymbolTable`, `FakeSection`, `FakeSectionChunk`, and numerous `Timer` instances such as `rootTimer`, `inputFileTimer`, `ltoTimer`, `gcTimer`, `icfTimer`, map timers, writer timers, and PDB timers.

## Control Flow

Construction initializes members in declaration order through the initializer list. The driver and symbol table receive `*this`; fake LTO sections are created with executable or initialized-data characteristics; timers are nested under either total linking, map emission, PDB emission, or object-add phases.

## Dependencies

It includes `COFFLinkerContext.h`, `Symbols.h`, and `llvm/BinaryFormat/COFF.h`. It depends on the member declarations in `COFFLinkerContext.h` and LLVM COFF section-characteristic constants.

## Integration Points

Every COFF link operation creates and passes around this context. Timers are used by the driver, writer, PDB emission, LTO, GC, and ICF code. Fake LTO section chunks provide placeholder sections while parsing bitcode inputs.

## Risks

Initializer order must match header declaration order. Timer parent relationships affect profiling output. Context-owned objects such as the driver and symbol table assume the context is fully alive for the whole link.

## Test and Build Signals

Build signal is successful construction of the COFF backend. Runtime signals include normal COFF links, timer output consistency, and LTO/PDB tests that rely on initialized fake sections and timers.
