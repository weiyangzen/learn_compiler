# Research: sources/linux/drivers/irqchip/irq-riscv-aplic-main.c

## Purpose
This is the common RISC-V APLIC platform driver and shared helper implementation. It initializes APLIC hardware, chooses direct or MSI mode, manages source type/mask operations, and saves/restores state across power transitions.

## Important APIs/data structures
- `struct aplic_priv` is defined in the companion header and stores common device, MMIO, GSI, source count, IDC count, MSI config, and saved register state.
- `aplic_irq_mask()`, `aplic_irq_unmask()`, and `aplic_irq_set_type()` are shared irq chip callbacks for direct and MSI modes.
- `aplic_setup_priv()` parses OF or ACPI interrupt source metadata and initializes all source registers.
- `aplic_init_hw_global()` enables the APLIC domain and optionally MSI delivery mode.

## Control flow
Probe maps MMIO, chooses MSI mode from `msi-parent` or ACPI IMSIC availability, and calls the direct or MSI setup routine. Common setup determines source and IDC counts, clears all interrupt enable and source configuration registers, allocates saved state, and registers PM hooks. Syscore and genpd callbacks save target/source/enable state before suspend or power-off and restore domain configuration, MSI address registers, source configuration, targets, enable bits, and direct-mode IDC delivery on resume.

## Dependencies
The file depends on RISC-V APLIC register definitions, OF and ACPI firmware parsing, IMSIC ACPI helpers, PM domains, PM runtime, syscore operations, platform devices, and the direct/MSI setup files.

## Integration points
It registers a built-in platform driver for `riscv,aplic` and ACPI ID `RSCV0002`. Direct mode is implemented in `irq-riscv-aplic-direct.c`; MSI mode is implemented in `irq-riscv-aplic-msi.c`; both use the shared callbacks and `aplic_priv`.

## Risks
State save loops depend on source IDs being one-based while arrays are zero-based; off-by-one mistakes would break resume. Probe mode selection is firmware-sensitive. `aplic_irqdomain_translate()` warns but still relies on callers to avoid zero source IDs.

## Test/build signals
Runtime signals are successful mode-specific setup, APLIC domaincfg accepting requested bits, correct source type writes, interrupt enable masking/unmasking through `SETIENUM` and `CLRIENUM`, and interrupt delivery continuing after suspend/resume or genpd power cycling.
