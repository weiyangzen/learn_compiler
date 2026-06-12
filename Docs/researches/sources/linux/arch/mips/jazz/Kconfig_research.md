# Research: sources/linux/arch/mips/jazz/Kconfig

## Purpose
Exposes the legacy Jazz-machine configuration options and associates each supported board with non-coherent DMA and endianness properties required by the Jazz platform code.

## Important APIs/Data Structures
Important symbols are `ACER_PICA_61`, `MIPS_MAGNUM_4000`, and `OLIVETTI_M700`, each gated by `MACH_JAZZ` and selecting platform features such as `DMA_NONCOHERENT` and `SYS_SUPPORTS_BIG_ENDIAN`.

## Control Flow
Each config entry independently exposes one Jazz-family board, depends on the generic Jazz machine umbrella, and contributes board-specific capability selections into the rest of the architecture build.

## Dependencies
Depends on `MACH_JAZZ` and broader MIPS Kconfig infrastructure. The selected DMA and endian capabilities are consumed by low-level DMA, IRQ, and driver code built for these systems.

## Integration Points
Integrated into the MIPS machine menu so selecting a Jazz system pulls in the `arch/mips/jazz` objects and adjusts generic architecture expectations for that hardware family.

## Risks
These boards rely on old, platform-specific assumptions. A mistaken select can break DMA behavior or endian-sensitive drivers in ways that are only visible on rarely tested hardware or emulators.

## Test/Build Signals
Build signal is the expected enablement of Jazz platform objects and options. Runtime confidence depends on board or emulator boot tests plus device behavior on non-coherent DMA paths.
