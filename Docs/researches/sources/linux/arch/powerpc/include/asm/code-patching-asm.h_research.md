# Research: sources/linux/arch/powerpc/include/asm/code-patching-asm.h

## Purpose
Provides a tiny assembly helper for defining named patch sites in PowerPC code streams.

## Important APIs/data structures
The sole API is the `.macro patch_site label name`, which emits a `.rodata` symbol containing a relative 32-bit offset from the metadata entry to the labeled instruction site.

## Control flow
Assembly code invokes `patch_site` near an instruction sequence that may be rewritten later. The macro switches to `.rodata`, emits aligned metadata, and returns to the previous section.

## Dependencies
Requires assembler support for `.pushsection`, `.balign`, `.global`, and relative expression emission.

## Integration points
Used by low-level patching infrastructure and hand-written assembly that needs discoverable patch locations.

## Risks
The metadata is only useful if the consumer interprets the relative offset using the same convention. Section placement and alignment assumptions are part of the contract.

## Test/build signals
Build validation is successful assembly and linkage of users. Runtime validation depends on code-patching logic finding and updating the intended instruction sites.
