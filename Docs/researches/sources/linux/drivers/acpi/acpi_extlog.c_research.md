# Research: sources/linux/drivers/acpi/acpi_extlog.c

## Purpose
This file implements Extended MCA Error Log support. It maps firmware-provided L1 and error-log tables, registers an MCE decode notifier, and converts extended machine-check records into printk, trace, RAS, PCIe AER, and CXL error handling paths.

## Important APIs/Data Structures
`struct extlog_l1_head` describes the firmware L1 directory header. Global state tracks physical and mapped addresses for the L1 directory and elog table, per-CPU entry count, and an `elog_buf` scratch copy. Core functions are `extlog_get_l1addr()`, `extlog_elog_entry_check()`, `extlog_print()`, `extlog_init()`, and `extlog_exit()`. `extlog_mce_dec` is the notifier registered with the machine-check decode chain.

## Control Flow
Init first checks CPU MCG capability bits and fetches the L1 directory physical address through a platform `_DSM` under `\\_SB`. It validates alignment, maps the L1 header to discover lengths, remaps the full L1 table and elog table, allocates a copy buffer, registers the MCE notifier, and sets the OS opt-in flag in firmware memory. On each machine-check callback, `extlog_print()` finds the per-CPU/bank entry, ignores empty records or ones already consumed by CEC, copies the firmware record into `elog_buf`, clears the firmware block status so BIOS can reuse it, and either prints the CPER record directly or emits richer per-section handling for memory, PCIe, CXL, and non-standard sections.

## Dependencies
The file depends on x86 MCE infrastructure, ACPI APEI/GHES/CPER definitions, EDAC/RAS trace plumbing, optional PCIe AER helpers, and CXL event handling.

## Integration Points
Integration is with firmware `_DSM`, machine-check decode registration, RAS userspace consumers, AER logging, and CXL protocol-error workqueues.

## Risks
This code trusts firmware-provided table geometry enough to map physical memory regions, so malformed tables are high-impact. There is explicit fallback and warning text when resource reservations or mappings fail. Clearing `block_status` hands ownership back to firmware; if downstream handlers fail after that point, the original record is only preserved in the copied buffer.

## Test/Build Signals
Build is gated by `CONFIG_ACPI_EXTLOG`, which depends on x86 MCE/APIC/EDAC and selects APEI/CPER helpers. Runtime validation requires supported hardware, a functioning `_DSM` address lookup, successful resource mapping, notifier registration, and visible extended-error output or trace events on injected/captured MCEs.
