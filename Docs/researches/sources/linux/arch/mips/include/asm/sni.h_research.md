# Research: sources/linux/arch/mips/include/asm/sni.h

## Purpose
This header gathers Siemens Nixdorf Information Systems (SNI) MIPS platform constants: board IDs, CPU IDs, ASIC PCI MMIO registers, interrupt assignments, IDPROM locations, and board-specific init entry points.

## Important APIs/Data Structures
The file is macro- and prototype-driven. It defines board identifiers (`SNI_BRD_*`), RM400 CPU IDs (`SNI_CPU_*`), dozens of MMIO register addresses for big-endian and little-endian ASIC PCI configurations (`PCIMT_*`), interrupt-pending bits (`IT_*`), PCI/EISA/board interrupt numbers, SNI IDPROM offsets, and board-init/IRQ-init function prototypes such as `sni_a20r_init`, `sni_pcit_init`, and `sni_pcimt_irq_init`. It also declares `sni_brd_type` and the common IRQ entry hook pointer `sni_hwint`.

## Control Flow
The file’s main control logic is compile-time endianness selection: `__MIPSEL__`, `CONFIG_CPU_BIG_ENDIAN`, and `CONFIG_CPU_LITTLE_ENDIAN` alter MMIO register addresses and IDPROM byte selection. There is also a small configuration-based function path for `sni_eisa_root_init()`, which compiles to either an external declaration or a zero-returning inline stub depending on `CONFIG_EISA`.

## Dependencies
It includes `<linux/irqreturn.h>` and expects MIPS address-space macros such as `CKSEG1ADDR` and IRQ-base constants like `MIPS_CPU_IRQ_BASE` to exist. The extern function declarations depend on corresponding board-support implementations elsewhere.

## Integration Points
SNI platform detection, PCI/EISA setup, interrupt-controller initialization, IDPROM parsing, and board-specific machine setup all integrate through this header. It is effectively the platform constant table for multiple SNI machine families.

## Risks
The dual endianness address map is the primary sharp edge: reading or writing the wrong register offset for the configured endianness will break platform bring-up. The header also centralizes many fixed IRQ assignments and board IDs, so stale values would misidentify hardware or route interrupts incorrectly.

## Test/Build Signals
Build signal: successful compilation under both endian configurations and with or without EISA support. Runtime signals are correct board identification from IDPROM, working ASIC PCI register access, and correct board-specific IRQ initialization paths.
