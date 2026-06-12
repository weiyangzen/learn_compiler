# Research: sources/linux/arch/m68k/68000/Makefile

## Purpose
This Makefile enumerates the architecture objects used for m68k 68000-core CPU support, including base interrupt/timer/startup objects plus optional ROM-vector and board-specific objects.

## Important APIs/data structures
- Always-built objects: `entry.o`, `ints.o`, `timers.o`, `m68328.o`, `head.o`.
- Conditional objects:
  - `obj-$(CONFIG_ROM) += romvec.o`
  - `obj-$(CONFIG_DRAGEN2) += dragen2.o`
  - `obj-$(CONFIG_UCSIMM) += ucsimm.o`
  - `obj-$(CONFIG_UCDIMM) += ucsimm.o`

## Control flow
- Kbuild includes the baseline 68000 support objects unconditionally for this CPU family directory.
- Additional objects are added depending on ROM configuration and selected board/platform options.

## Dependencies
- Linux Kbuild configuration variables.
- The source files corresponding to the listed object names in the same directory.

## Integration points
- Defines which low-level CPU-family and board glue is linked into m68k builds targeting 68000-derived systems.

## Risks
- Mostly declarative; the main risk is configuration combinations that omit required board support or include conflicting board objects.

## Test/build signals
- Build signal: object list changes in the m68k/68000 subtree according to `CONFIG_ROM`, `CONFIG_DRAGEN2`, `CONFIG_UCSIMM`, and `CONFIG_UCDIMM`.
