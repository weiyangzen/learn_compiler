# Research: sources/llvm-project/lld/test/COFF/reloc-discarded.s

## Purpose
Verifies robust diagnostics for relocations against symbols in discarded COMDAT sections, with and without garbage collection and demangling.

## Important APIs/Data Structures
`llvm-mc`, `lld-link -opt:ref`, `-opt:noref`, `-demangle:no`, COMDAT associative/discarded symbols, and diagnostic source locations.

## Control Flow
A temporary object defining a discardable global is paired with this assembly, which references a discarded associated symbol. Three failing links check default, no-GC, and no-demangle diagnostics.

## Dependencies
Uses COFF COMDAT selection, relocation validation, C++ symbol demangling, and source attribution in error messages.

## Integration Points
Covers error reporting after section selection but before executable emission for both optimized and non-optimized links.

## Risks
Historically this class can assert instead of diagnose; demangling changes can also hide the raw symbol needed by build systems.

## Test/Build Signals
FileCheck expects the demangled `int __cdecl assoc_global(void)` message, source object reference, and raw decorated name under `-demangle:no`.
