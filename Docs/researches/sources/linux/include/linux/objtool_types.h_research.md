# Research: sources/linux/include/linux/objtool_types.h

## Purpose
Defines the compact metadata formats and constants shared between kernel annotations and objtool.

## Important APIs/data structures
Important data structures are `struct unwind_hint`, `struct unwind_hint_regs`, and `struct noinstr_validation`. Constants identify unwind hint types, register encodings, and validation marker layouts.

## Control flow
Annotation macros in neighboring headers emit records with these layouts into discard sections; objtool parses them and uses the offsets, stack-register fields, type, and signal flag to seed control-flow and unwind analysis.

## Dependencies
Depends on fixed-width Linux integer types and architecture conventions for stack/register numbering.

## Integration points
Integrates source-level annotations with the external objtool binary by defining the ABI of the metadata sections.

## Risks
Field order, size, and meaning are build-tool ABI. Changing them without updating objtool breaks validation or generates wrong unwind metadata.

## Test/build signals
Build signals are objtool's ability to parse generated sections. Runtime signal is indirect: correct ORC/frame unwinding for paths that require hints.
