# Research: sources/linux/arch/mips/include/asm/mach-bcm63xx/bcm63xx_cpu.h

## Purpose
This header is the central BCM63xx CPU, register-set, and IRQ topology contract. It defines supported CPU IDs, exported CPU identity/frequency helpers, the register-set enum and per-SoC base addresses, table-generator macros for register and IRQ lookup, and machine-control declarations such as halt/reboot and memory-size reporting.

## Important APIs/Data Structures
Key items are the CPU ID constants, `bcm63xx_cpu_init()`, `bcm63xx_get_cpu_rev()`, `bcm63xx_get_cpu_freq()`, `bcm63xx_get_cpu_id()`, the `BCMCPU_IS_*` predicates, `enum bcm63xx_regs_set`, `bcm63xx_regset_address()`, `enum bcm63xx_irq`, `bcm63xx_get_irq_number()`, and the exported tables `bcm63xx_regs_base` and `bcm63xx_irqs`.

## Control Flow
Early boot initializes `bcm63xx_cpu_id` and related tables. Higher-level code then branches on CPU identity, fetches MMIO base addresses by logical register-set ID, and resolves logical IRQ roles through the per-CPU IRQ table. The large macro tables let shared code stay generic while still binding to chip-specific addresses and interrupt numbers.

## Dependencies
The header includes `linux/types.h` and `linux/init.h` and relies on `IRQ_INTERNAL_BASE` from the IRQ layer for the per-CPU interrupt constants. It also depends on configuration symbols that decide which CPU IDs are legal in `__bcm63xx_get_cpu_id()`.

## Integration Points
This file is the backbone for almost every BCM63xx machine header. `bcm63xx_io.h` uses its register-set addressing, `bcm63xx_gpio.h` uses CPU IDs, device-registration headers rely on the IRQ and address tables, and board/NVRAM code relies on the identity helpers.

## Risks
The header encodes a large amount of variant-specific information, including many `0xdeadbeef` placeholders for unsupported blocks. Consumers must treat those placeholders as non-usable regions. Any mismatch between the active CPU ID and the selected register/IRQ tables would break broad parts of the platform at once.

## Test/Build Signals
Build signals include successful configuration of the selected CPU variants and consistent use of the generated tables. Runtime signals are correct CPU identification, valid MMIO mappings, accurate IRQ routing, correct reported CPU frequency, and working halt/reboot paths.
