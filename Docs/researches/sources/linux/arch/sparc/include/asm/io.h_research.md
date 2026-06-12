# Research: sources/linux/arch/sparc/include/asm/io.h

## Purpose
Acts as the architecture-level SPARC I/O wrapper that selects 32-bit or 64-bit implementations and adds shared big-endian accessor aliases.

## Important APIs/Data Structures
- Compile-time dispatch to `io_64.h` or `io_32.h`.
- Shared aliases: `readb_be`, `readw_be`, `readl_be`, `writeb_be`, `writew_be`, `writel_be`.
- Pulls in `asm-generic/io.h` for generic helper layers.

## Control Flow
Compilation chooses the architecture-specific implementation first; then this wrapper exposes common endian-named operations on top of the raw accessor set.

## Dependencies
- Depends on `__sparc__` and `__arch64__` preprocessor selection.
- Extends the lower-level accessors defined by the selected sub-header.

## Integration Points
Any generic kernel code including `<asm/io.h>` lands here and then reaches the SPARC32 or SPARC64 implementation transparently.

## Risks
Wrapper drift is the main risk: if the selected sub-header changes raw accessor semantics, these shared aliases inherit that behavior automatically. Endian naming must stay aligned with the lower layers.

## Test/Build Signals
Build signal is cross-architecture compile success for both SPARC32 and SPARC64. Runtime signal is consistent MMIO behavior through the generic Linux I/O API surface.
