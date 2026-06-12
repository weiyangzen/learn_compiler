# Research: sources/linux/arch/powerpc/include/asm/io-defs.h

## Purpose
Supplies the macro expansion list used by `io.h` to generate PCI/port I/O accessors. It is intentionally includable multiple times under different macro definitions.

## Important APIs/Data Structures
- `DEF_PCI_AC_RET` and `DEF_PCI_AC_NORET` are invoked to declare or define `inb/inw/inl`, `outb/outw/outl`, and block I/O helpers `ins*` / `outs*`.

## Control Flow
- There is no runtime logic.
- The including header defines expansion macros, includes this file, and receives declarations or inline wrapper definitions for the standard port-I/O API surface.

## Dependencies
- Completely dependent on the including context to provide `DEF_PCI_AC_RET` and `DEF_PCI_AC_NORET`.

## Integration Points
- `asm/io.h` is the direct consumer and uses this file to avoid duplicating the accessor inventory.

## Risks
- Because this file is macro-only, misuse comes from mismatched expansion macros in the includer.
- Any accessor omission or reorder here affects the generated port-I/O API uniformly.

## Test/Build Signals
- Compile-time validation occurs indirectly through successful `io.h` builds.
- There are no runtime signals local to this file.
