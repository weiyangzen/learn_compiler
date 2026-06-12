# Research: sources/linux/arch/mips/include/asm/mach-bcm63xx/bcm63xx_io.h

## Purpose
This header defines the BCM63xx physical I/O memory map and the inline access layer for CPU-specific register sets. It gives standard PCMCIA/PCI/PCIe windows, raw read/write macros, and logical register-set helpers built on top of `bcm63xx_regset_address()`.

## Important APIs/Data Structures
Important interfaces are the physical window constants (`BCM_PCMCIA_*`, `BCM_PCI_*`, `BCM_PCIE_*`), the raw access macros `bcm_read*`/`bcm_write*`, the generic register-set helpers `bcm_rset_read*`/`write*`, and convenience wrappers such as `bcm_perf_readl()`, `bcm_gpio_writel()`, `bcm_uart0_readl()`, and others.

## Control Flow
Low-level platform and driver code determines a logical register set, resolves it through `bcm63xx_regset_address()`, and then performs typed MMIO through these macros. The helpers keep shared code independent of the exact per-CPU base addresses defined in `bcm63xx_cpu.h`.

## Dependencies
The header includes `bcm63xx_cpu.h` and depends directly on `bcm63xx_regset_address()` and the register-set enum. It also assumes the MIPS mapping conventions behind `BCM_REGS_VA(x)`.

## Integration Points
This file is the common MMIO facade for nearly all BCM63xx machine code: GPIO, timer, watchdog, UART, MPI, PCMCIA, PCIe, SDRAM/MEMC/DDR, and misc blocks all use these helpers.

## Risks
The raw access macros are intentionally thin and perform no barriers or validation. If `bcm63xx_regset_address()` points at an unsupported `0xdeadbeef` placeholder or if a driver uses the wrong register-set helper for a given CPU, the failure will be immediate and low-level.

## Test/Build Signals
Build success depends on the CPU header exporting the required register-set definitions. Runtime validation is correct MMIO access to the intended hardware blocks across multiple BCM63xx CPU variants.
