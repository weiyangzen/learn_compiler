# Research: sources/linux/arch/m68k/include/asm/io.h

## Purpose
Selects the appropriate m68k I/O access model and then layers generic Linux I/O helpers on top.

## Important APIs/Data Structures
- Chooses `asm/io_no.h` for uClinux/ColdFire-style no-MMU access and `asm/io_mm.h` otherwise.
- Aliases `gf_ioread32` and `gf_iowrite32` to big-endian 32-bit helpers.

## Control Flow
- Entirely compile-time selection through `#if defined(__uClinux__) || defined(CONFIG_COLDFIRE)`.

## Dependencies
- Depends on either `io_no.h` or `io_mm.h`, then on `asm-generic/io.h`.

## Integration Points
- This is the standard include path for drivers using `<asm/io.h>` on m68k, so it sits in front of almost all MMIO/PIO access patterns.

## Risks
- The top-level selection is broad; using the wrong branch would change access semantics, endianness handling, and address translation for all included drivers.

## Test/Build Signals
- Build signal is architecture-wide successful inclusion from drivers and core code.
- Validation comes from matching runtime behavior of MMIO, port I/O, and generic helper expansion on both MMU and no-MMU targets.
