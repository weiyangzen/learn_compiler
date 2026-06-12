# Research: sources/linux/arch/s390/include/asm/ipl.h

## Purpose
Defines s390 initial-program-load and re-IPL data formats, type classification, save-area helpers, and DIAG 308 control interfaces used during boot, reboot, dump, and kexec-related flows.

## Important APIs/data structures
Core types are `struct ipl_parameter_block`, `enum ipl_type`, `struct ipl_info`, `struct ipl_report`, `struct ipl_report_component`, and `struct ipl_report_certificate`. Important APIs include `setup_ipl()`, `set_os_info_reipl_block()`, `ipl_block_get_ascii_vmparm()`, `ipl_report_init()`, `ipl_report_add_component()`, `ipl_report_add_certificate()`, `diag308()`, `store_status()`, and `lgr_info_log()`.

## Control flow
The header describes a flow where firmware-supplied or generated IPL parameter blocks are classified into CCW/FCP/ECKD/NVME/NSS types, optional save areas and reports are built, and DIAG 308 operations drive reset, store, or reload actions. `is_ipl_type_dump()` is the fast path that lets callers branch for dump-specific behavior.

## Dependencies
Depends on lowcore, setup/page helpers, channel-I/O IDs, vector register types for save areas, and the UAPI IPL structure definitions.

## Integration points
This file sits between firmware/diagnose interfaces, crash dump logic, kexec/report generation, and OS info export. It also feeds boot-time identity about the device or medium used to load the kernel.

## Risks
These structures are firmware-facing and page-aligned, so layout drift is dangerous. Mistakes around DIAG 308 subcodes, dump-type detection, or report component/certificate assembly would affect reboot reliability, crash dumps, or secure-load reporting.

## Test/build signals
Signals come from successful boot/reboot/dump flows, kexec integration, and any code that parses or emits IPL reports. Compile-time compatibility with UAPI IPL definitions is necessary but not sufficient because the real validation is firmware interaction.
