# Research: sources/linux/arch/riscv/include/asm/irq.h

## Purpose
This header provides interrupt management for the RISC-V Linux port, with its visible interface centered on `riscv_acpi_get_gsi_info`, `acpi_rintc_index_to_hartid`, `acpi_rintc_ext_parent_to_hartid`, `acpi_rintc_get_plic_nr_contexts`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `riscv_acpi_get_gsi_info`, `acpi_rintc_index_to_hartid`, `acpi_rintc_ext_parent_to_hartid`, `acpi_rintc_get_plic_nr_contexts`, `acpi_rintc_get_plic_context`, `acpi_rintc_get_imsic_mmio_info`, `riscv_acpi_update_gsi_range`, `arch_trigger_cpumask_backtrace`, `riscv_set_intc_hwnode_fn`, `riscv_get_hart_index`.
- Important data shapes include structs `struct fwnode_handle`, `struct resource` and enums `enum riscv_irqchip_type`.
- Notable macros/constants: `_ASM_RISCV_IRQ_H`, `INVALID_CONTEXT`, `arch_trigger_cpumask_backtrace`.

## Control Flow
This file exposes behavior through helpers such as `riscv_acpi_get_gsi_info`, `acpi_rintc_index_to_hartid`, `acpi_rintc_ext_parent_to_hartid`, `acpi_rintc_get_plic_nr_contexts`, `acpi_rintc_get_plic_context`, `acpi_rintc_get_imsic_mmio_info`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_IRQ_H, ifdef  CONFIG_SMP, ifdef  CONFIG_ACPI.

## Dependencies
- Direct includes: `linux/interrupt.h`, `linux/linkage.h`, `asm-generic/irq.h`.
- Important build-time gates: `CONFIG_SMP`, `CONFIG_ACPI`.

## Integration Points
Integration happens through callers of `riscv_acpi_get_gsi_info`, `acpi_rintc_index_to_hartid`, `acpi_rintc_ext_parent_to_hartid`, `acpi_rintc_get_plic_nr_contexts`, `acpi_rintc_get_plic_context`; neighbor headers such as `linux/interrupt.h`, `linux/linkage.h`, `asm-generic/irq.h`; type contracts like `struct fwnode_handle`, `struct resource`. In practice this places the file inside the RISC-V interrupt management layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_SMP`, `CONFIG_ACPI`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `riscv_acpi_get_gsi_info`, `acpi_rintc_index_to_hartid`, `acpi_rintc_ext_parent_to_hartid`, `acpi_rintc_get_plic_nr_contexts`, `acpi_rintc_get_plic_context`, `acpi_rintc_get_imsic_mmio_info`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
