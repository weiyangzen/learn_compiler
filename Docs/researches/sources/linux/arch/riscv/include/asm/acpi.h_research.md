# Research: sources/linux/arch/riscv/include/asm/acpi.h

## Purpose
This header provides ACPI integration for the RISC-V Linux port, with its visible interface centered on `disable_acpi`, `enable_acpi`, `acpi_has_cpu_in_madt`, `arch_fix_phys_package_id`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `disable_acpi`, `enable_acpi`, `acpi_has_cpu_in_madt`, `arch_fix_phys_package_id`, `acpi_init_rintc_map`, `acpi_get_riscv_isa`, `acpi_get_cbo_block_size`, `acpi_map_cpus_to_nodes`.
- Important data shapes include structs `struct acpi_madt_rintc`, `struct acpi_table_header`.
- Notable macros/constants: `_ASM_ACPI_H`, `PHYS_CPUID_INVALID`, `acpi_os_ioremap`, `acpi_strict`, `cpu_physical_id`.

## Control Flow
This file exposes behavior through helpers such as `disable_acpi`, `enable_acpi`, `acpi_has_cpu_in_madt`, `arch_fix_phys_package_id`, `acpi_init_rintc_map`, `acpi_get_riscv_isa`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_ACPI_H, ifdef  CONFIG_ACPI, ifdef  CONFIG_ACPI_NUMA.

## Dependencies
- There are no direct includes in this file, so its dependencies are mostly the preprocessor, build system, and consumers that expect the header name to exist.
- Important build-time gates: `CONFIG_ACPI`, `CONFIG_ACPI_NUMA`.

## Integration Points
Integration happens through callers of `disable_acpi`, `enable_acpi`, `acpi_has_cpu_in_madt`, `arch_fix_phys_package_id`, `acpi_init_rintc_map`; type contracts like `struct acpi_madt_rintc`, `struct acpi_table_header`. In practice this places the file inside the RISC-V ACPI integration layer.

## Risks
- `CONFIG_ACPI` and `CONFIG_ACPI_NUMA` stubs can silently turn discovery helpers into no-ops, so callers must behave correctly in both compiled forms.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_ACPI`, `CONFIG_ACPI_NUMA`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `disable_acpi`, `enable_acpi`, `acpi_has_cpu_in_madt`, `arch_fix_phys_package_id`, `acpi_init_rintc_map`, `acpi_get_riscv_isa`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
