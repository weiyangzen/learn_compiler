# Research: sources/linux/drivers/acpi/riscv/irq.c

## Purpose
This file builds RISC-V-specific ACPI interrupt-controller metadata. It discovers PLIC/APLIC/SYSMSI GSI ranges, maps GSIs back to ACPI handles or firmware nodes, sorts MADT irqchip probe order, and auto-generates ACPI dependency links from IRQ resources.

## Important APIs/Data Structures
- `struct riscv_ext_intc_list` is the core in-memory registry for one external interrupt controller range.
- `arch_sort_irqchip_probe()` sorts MADT subtypes so RINTC and IMSIC/APLIC probing happens in the architecture-required order.
- `riscv_acpi_register_ext_intc()`, `riscv_acpi_update_gsi_range()`, and `riscv_acpi_update_gsi_handle()` maintain the controller registry.
- Lookup helpers are `riscv_acpi_get_gsi_info()`, `riscv_acpi_get_gsi_domain_id()`, and the internal `riscv_acpi_get_gsi_handle()`.
- Auto-dependency creation is implemented by `arch_acpi_add_auto_dep()`, `riscv_acpi_add_prt_dep()`, and `riscv_acpi_add_irq_dep()`.

## Control Flow
- Early init parses MADT PLIC or APLIC subtables to register GSI ranges, then matches namespace devices via `_GSB`; SYSMSI devices are discovered separately because they lack MADT entries.
- Some ranges can be registered with a pending size, later finalized by `riscv_acpi_update_gsi_range()`.
- Dependency generation prefers `_PRT` for PCI routing tables; otherwise it walks `_CRS` IRQ resources, resolves their GSI parents, and calls `acpi_scan_add_dep()` so consumers wait for interrupt providers.

## Dependencies
- Depends on ACPI MADT parsing, ACPI namespace evaluation (`_GSB`, `_PRT`, `_CRS`), IRQ/resource APIs, and device scanning support.
- Uses the local `init.h` declarations so the architecture init hook can call into it.

## Integration Points
- The resulting GSI map is consumed by RISC-V interrupt controller drivers and by ACPI auto-dependency logic.
- This file is a prerequisite for correct ordering between ACPI-enumerated devices and their interrupt-domain providers.

## Risks
- Registry ordering and range adjustment logic are subtle; incorrect pending-range updates could assign GSIs to the wrong controller.
- Dependency creation allocates one-handle lists repeatedly; allocation failure is logged and skipped, which may leave missing dependencies rather than a hard failure.
- `_GSB` must match MADT-derived GSI bases correctly or later lookups fail.

## Test/Build Signals
- Boot logs around `_GSB` evaluation failures or missing GSI mapping entries are key runtime signals.
- Coverage should include PLIC-only, APLIC-only, and SYSMSI systems, plus `_PRT` and direct `_CRS` dependency discovery.
