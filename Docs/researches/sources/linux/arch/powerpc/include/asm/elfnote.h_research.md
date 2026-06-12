# Research: sources/linux/arch/powerpc/include/asm/elfnote.h

## Purpose
Defines the PowerPC-specific ELF note type used to publish kernel capability bitmaps.

## Important APIs/data structures
The sole constant is `PPC_ELFNOTE_CAPABILITIES`, documented as a `SHT_NOTE` entry named `"PowerPC"` whose descriptor is a capability bitmap interpreted by `arch/powerpc/kernel/note.S`.

## Control flow
There is no local logic. Producers and consumers use the note type constant to encode or locate the capabilities note.

## Dependencies
Self-contained; comments tie it to note generation in `note.S`.

## Integration points
Used by ELF note emission and any tooling/kernel logic parsing PowerPC capability notes.

## Risks
The note type is small but ABI-visible. Producer and consumer must agree on both note name and bitmap semantics.

## Test/build signals
Build signals are note assembly/linking. Runtime or tooling validation comes from successful parsing of PowerPC ELF capability notes.
