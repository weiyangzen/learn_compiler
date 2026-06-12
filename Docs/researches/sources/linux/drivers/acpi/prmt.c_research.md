# Research: sources/linux/drivers/acpi/prmt.c

## Purpose
Initializes and services ACPI Platform Runtime Mechanism (PRM) modules described by the PRMT table, allowing AML or in-kernel callers to invoke EFI runtime handlers through a controlled context structure.

## Important APIs/Data Structures
`struct prm_module_info` tracks one PRM module, its GUID, revision, updatable state, MMIO ranges, and a flexible array of `struct prm_handler_info`. `struct prm_context_buffer` and `struct prm_buffer` model the runtime context and AML-facing operation-region message buffer. Exported functions are `acpi_prm_handler_available()` and `acpi_call_prm_handler()`.

## Control Flow
`init_prmt()` looks up the PRMT table, parses each module entry with `acpi_parse_prmt()`, and if any modules were found installs an ACPI address-space handler for `ACPI_ADR_SPACE_PLATFORM_RT`. Parsing copies module metadata, MMIO range lists, and resolves EFI physical addresses for handlers and buffers into runtime virtual addresses with `efi_pa_va_lookup()`. AML writes into the PlatformRtMechanism opregion hit `acpi_platformrt_space_handler()`, which dispatches command codes for service execution or module transaction locking and reports status back in the message buffer. In-kernel callers bypass AML and use `acpi_call_prm_handler()` directly.

## Dependencies
Depends on ACPI table parsing, EFI runtime services and memory descriptors, `efi_call_acpi_prm_handler()`, GUID matching, and `linux/prmt.h` definitions. Without EFI runtime services, PRM handlers cannot run even if the table parses.

## Integration Points
Connects ACPI AML `PlatformRtMechanism` OperationRegion accesses to EFI runtime handlers and also provides an exported in-kernel invocation API keyed by handler GUID.

## Risks
The design depends on firmware-supplied physical addresses resolving correctly into EFI runtime virtual mappings. Partial parsing can leave handlers present but with NULL runtime addresses, and transaction locking is only a boolean per module, so concurrency semantics are minimal.

## Test/Build Signals
Boot logs such as `PRM: found N modules`, `EFI runtime services unavailable`, or handler-address warnings are the main signals. Functional validation comes from successful AML or direct GUID-based handler invocation returning translated EFI status codes.
