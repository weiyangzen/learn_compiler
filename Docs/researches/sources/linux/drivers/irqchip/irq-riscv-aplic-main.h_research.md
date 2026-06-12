# Research: sources/linux/drivers/irqchip/irq-riscv-aplic-main.h

## Purpose
This private header defines the shared state and helper interfaces used by the RISC-V APLIC common, direct-mode, and MSI-mode implementation files.

## Important APIs/data structures
- `APLIC_DEFAULT_PRIORITY` defines the default priority programmed into target registers.
- `struct aplic_msicfg` stores derived IMSIC address-format fields for APLIC MSI mode.
- `struct aplic_src_ctrl` and `struct aplic_saved_regs` hold source configuration, target, enable, domaincfg, and machine-mode MSI address state for resume.
- `struct aplic_priv` is the common per-controller state shared by all APLIC modes.

## Control flow
The header has compile-time control flow around `CONFIG_RISCV_APLIC_MSI`: `aplic_msi_setup()` is declared when MSI support is enabled and becomes an inline `-ENODEV` stub otherwise. Runtime control flow is implemented in the C files through the declared helpers.

## Dependencies
The header depends on Linux device, IO, IRQ, IRQ domain, and fwnode types. It also relies on APLIC register definitions from public RISC-V irqchip headers included by C files.

## Integration points
`irq-riscv-aplic-main.c` owns common helpers and calls `aplic_direct_setup()` or `aplic_msi_setup()`. Direct and MSI files include this header to access `aplic_priv` and shared callback prototypes.

## Risks
Because this is a private cross-file contract, changes to `struct aplic_priv` affect three translation units at once. The MSI stub makes non-MSI builds compile, but firmware requiring MSI mode will fail setup at runtime with `-ENODEV`.

## Test/build signals
Build signals include successful compilation with `CONFIG_RISCV_APLIC_MSI=y` and `n`. Runtime coverage is indirect: direct mode exercises `aplic_direct_setup()`, MSI mode exercises `aplic_msi_setup()`, and suspend/resume uses saved-state fields from this header.
