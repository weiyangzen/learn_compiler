# Research: sources/llvm-project/lld/test/COFF/Inputs/constant-export.ll

## Purpose
Provides an i686 Windows IR module with a common constant-string class reference and linker option exporting it as `CONSTANT`.

## Important APIs/Data Structures
Defines common global `@__CFConstantStringClassReference` and `!llvm.linker.options` containing `-export:___CFConstantStringClassReference,CONSTANT`.

## Control Flow
Compilation embeds directive metadata into the object; the linker reads the directive and creates a constant export entry.

## Dependencies
Depends on LLVM IR metadata lowering for linker options and COFF export directive parsing.

## Integration Points
Used by COFF tests for constant exports, often with import-side fixtures.

## Risks
The triple and leading underscores are architecture-sensitive. Changing i686 decoration can break the intended export spelling.

## Test/Build Signals
Signals include IR compilation and export-table checks for the CONSTANT flag.
