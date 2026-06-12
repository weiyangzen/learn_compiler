# Research: sources/linux/arch/mips/include/asm/mips-boards/bonito64.h

## Purpose
This header is the register map for the Bonito64 system controller used on several classic MIPS boards. It defines physical windows, register access macros, controller configuration bits, interrupt/GPIO registers, DMA/copier registers, and numerous field masks.

## Important APIs/data structures
- Physical memory window constants such as `BONITO_BOOT_BASE`, `BONITO_FLASH_BASE`, `BONITO_REG_BASE`, `BONITO_PCIIO_BASE`, and `BONITO_PCICFG_BASE`.
- `BONITO(x)`: raw MMIO accessor macro using `_pcictrl_bonito`.
- `BONITO_PCI_REG(x)` and named registers like `BONITO_PCICMD`, `BONITO_BONPONCFG`, `BONITO_BONGENCFG`, `BONITO_INTENSET`, `BONITO_INTISR`, `BONITO_PCICACHECTRL`, `BONITO_LDMA*`, `BONITO_COP*`.
- Large sets of bit definitions for configuration, SDRAM setup, PCI errors, cache control, and DMA fields.
- External controller pointers `_pcictrl_bonito` and `_pcictrl_bonito_pcicfg`.

## Control flow
The header itself is declarative, but it encodes the register programming flow used by board code:
1. Early platform code initializes `_pcictrl_bonito`.
2. Callers use `BONITO()`-based macros to read/write controller registers.
3. Setup code programs boot, SDRAM, PCI, interrupt, and DMA state by composing the provided bit masks.

## Dependencies
- Requires `u32` and a properly initialized `_pcictrl_bonito`.
- Uses volatile raw dereferences rather than Linux accessor helpers.
- Included by higher-level board headers such as `generic.h`.

## Integration points
- Central to Malta-like and Bonito-based board initialization, PCI host bridge code, interrupt routing, and DMA/copier support.
- Provides low-level register semantics consumed by platform firmware shims and debug code.

## Risks
- Heavy use of raw `volatile u32 *` dereferences skips endian, ordering, and sparse `__iomem` checking.
- The file is large and highly hardware-specific; misusing a bitfield or using it on the wrong board would produce difficult-to-debug failures.
- Some controller knowledge is encoded only in names and comments, not in typed helper functions.

## Test/build signals
- Build signal is successful inclusion from board/PCI code with `_pcictrl_bonito` defined.
- Runtime signals include working SDRAM sizing, interrupt delivery, PCI enumeration, and Bonito DMA operation on supported hardware.
