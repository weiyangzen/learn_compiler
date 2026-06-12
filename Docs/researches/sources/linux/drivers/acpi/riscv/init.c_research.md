# Research: sources/linux/drivers/acpi/riscv/init.c

## Purpose
This file is the RISC-V ACPI architecture init hook. It wires early RISC-V-specific ACPI setup into the generic ACPI bring-up path.

## Important APIs/Data Structures
- `acpi_arch_init()` is the only function.

## Control Flow
- Init always calls `riscv_acpi_init_gsi_mapping()`.
- It conditionally calls `riscv_acpi_rimt_init()` when `CONFIG_ACPI_RIMT` is enabled.

## Dependencies
- Depends on declarations from `init.h` and the implementations in `irq.c` and `rimt.c`.

## Integration Points
- This is the entry point that makes the RISC-V IRQ-domain map and optional RIMT table available before downstream ACPI-enumerated devices rely on them.

## Risks
- The function is intentionally small, so most risk is sequencing: if this hook runs too late, device dependency and IOMMU setup would miss required table state.

## Test/Build Signals
- Since the function is `__init`, boot-time validation is the main signal.
- Build configs with and without `CONFIG_ACPI_RIMT` should both compile and link.
