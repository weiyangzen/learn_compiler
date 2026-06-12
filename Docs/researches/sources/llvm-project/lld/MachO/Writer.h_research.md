# Research: sources/llvm-project/lld/MachO/Writer.h

## Purpose
Declares the Mach-O writer entry points and the base load-command interface used by concrete command serializers.

## Important APIs/Data Structures
`LoadCommand` defines `getSize` and `writeTo`. The file declares templated `writeResult<LP>`, `resetWriter`, `createSyntheticSections`, `addNonLazyBindingEntries`, and global `firstTLVDataSection`.

## Control Flow
The driver or backend setup calls `createSyntheticSections`, then `writeResult<LP64>` or `writeResult<ILP32>` after target/config/input preparation. Internal writer code adds concrete load commands through the abstract interface.

## Dependencies
Depends only on fixed-width integer declarations and forward declarations for output/input sections and symbols.

## Integration Points
Included by synthetic section declarations and Mach-O backend entry code. The template entry point bridges layout pointer-width policy into the concrete writer implementation.

## Risks
Template declarations must stay synchronized with explicit instantiations in `Writer.cpp`. Global `firstTLVDataSection` needs reset discipline across links.

## Test/Build Signals
Compilation catches API drift. Mach-O end-to-end tests verify that the declared entry points produce runnable or inspectable binaries.
