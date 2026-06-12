# Research: sources/linux/include/linux/irqchip/riscv-imsic.h

## Purpose
This header defines RISC-V IMSIC constants and configuration structures for per-hart MSI interrupt files.

## Important APIs and Data Structures
Constants define IMSIC MMIO page size, endian set-pending offsets, interrupt ID range, CSR ranges for delivery, threshold, pending, and enable bits. `struct imsic_local_config` stores per-CPU MSI physical/virtual address. `struct imsic_global_config` describes the MSI target-address scheme, base address, interrupt identity counts, guest files, and per-CPU local configs. APIs include `imsic_get_global_config()`, `imsic_platform_acpi_probe()`, and `imsic_acpi_get_fwnode()`.

## Control Flow
IMSIC setup discovers global address encoding, creates per-CPU interrupt-file mappings, and exposes configuration for APLIC/MSI users. ACPI helpers provide firmware-node discovery when ACPI and IMSIC are enabled.

## Dependencies
The header depends on Linux types, bitops, device and fwnode types, plus `CONFIG_RISCV_IMSIC` and ACPI feature flags.

## Integration Points
It integrates RISC-V MSI delivery with irqchip drivers, ACPI discovery, per-CPU interrupt files, and guest interrupt-file support.

## Risks
The global MSI address encoding must match hardware exactly. Incorrect identity counts or guest file counts can overrun interrupt files or reject valid MSI IDs.

## Test/Build Signals
Builds should cover IMSIC enabled/disabled and ACPI combinations. Runtime tests should validate per-CPU MSI delivery, threshold/enable behavior, global config reporting, and ACPI fwnode lookup.
