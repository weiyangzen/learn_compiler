# Research: sources/linux/drivers/acpi/acpica/exregion.c

## Purpose
Provides ACPICA’s default operation-region handlers for system memory, system IO, PCI config space, CMOS, PCI BAR space, and data-table regions. This is the executor-to-hardware bridge when no platform-specific override is installed.

## Important APIs/Data Structures
- `acpi_ex_system_memory_space_handler`, `acpi_ex_system_io_space_handler`, `acpi_ex_pci_config_space_handler`, `acpi_ex_cmos_space_handler`, `acpi_ex_pci_bar_space_handler`, and `acpi_ex_data_table_space_handler` are the exposed handlers.
- `struct acpi_mem_space_context` and `struct acpi_mem_mapping` cache mapped system-memory windows.
- `struct acpi_pci_id` carries PCI segment/bus/device/function data for config space accesses.
- IO and config accesses delegate to `acpi_hw_read_port`, `acpi_hw_write_port`, `acpi_os_read_pci_configuration`, and `acpi_os_write_pci_configuration`.

## Control Flow
The system-memory handler validates bit width, optionally enforces alignment, then tries to satisfy the request from a cached mapping list. If no mapping covers the address, it allocates a new mapping descriptor, maps at most one page without crossing the region/page boundary, and then performs a width-specific read or write via typed memory macros. The system-IO and PCI-config handlers are simpler wrappers that log the access and dispatch read/write calls based on the `function` argument. CMOS and PCI BAR handlers are placeholders that currently just return success. The data-table handler treats the region as an in-memory byte window and services reads/writes with `memcpy`.

## Dependencies
Only includes `accommon.h` and `acinterp.h`, but depends on the hardware and OS abstraction layers for memory mapping, IO port access, and PCI config operations. PCI handlers are compiled only under `ACPI_PCI_CONFIGURED`.

## Integration Points
These functions are installed as address-space handlers for executor field access paths. The region context objects are created elsewhere, but their shape is assumed here. The memory handler’s cached mappings feed directly from AML region accesses and therefore sit on the hot path for field IO.

## Risks
System-memory mapping reuse is stateful and easy to invalidate if region context ownership changes. The file deliberately maps only a page-sized slice, so multi-access fields depend on repeated remapping behavior elsewhere. CMOS and PCI BAR handlers are effectively stubs, which is important if a platform expects real behavior there. The data-table handler assumes the region context pointer range is already valid and does no bounds checking itself.

## Test/Build Signals
Build signals include the `ACPI_PCI_CONFIGURED` conditional sections and the optional `ACPI_MISALIGNMENT_NOT_SUPPORTED` alignment enforcement. Runtime instrumentation is strong for memory/IO/PCI accesses through `ACPI_DB_INFO` logging and explicit `AE_BAD_PARAMETER`, `AE_NO_MEMORY`, and alignment/value errors. Good coverage would exercise repeated memory accesses across page boundaries, IO reads/writes, PCI config regions, and data-table reads/writes.
