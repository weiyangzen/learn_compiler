# Research: sources/linux/drivers/firmware/efi/cper-x86.c

## Purpose
This file decodes IA32/X64 processor sections from UEFI CPER records. It interprets cache, TLB, bus, and machine-check-style error information plus processor register contexts for x86-family processor error reports.

## Important APIs/Data Structures
The main API is `cper_print_proc_ia()`. Local helpers classify error-info GUIDs into `ERR_TYPE_CACHE`, `ERR_TYPE_TLB`, `ERR_TYPE_BUS`, or `ERR_TYPE_MS`. Bitfield macros extract validation bits, transaction type, operation, level, processor-context-corrupt state, precision, restartability, and overflow. String tables describe operations and context types.

## Control Flow
`cper_print_proc_ia()` prints LAPIC and CPUID information when validation bits allow, walks the number of error-info structures encoded in validation bits, decodes each using `print_err_info()` or `print_err_info_ms()`, and then walks context records to print MSR/MMIO or register-context data.

## Dependencies
The file depends on `linux/cper.h`, ACPI definitions, GUID comparison helpers, bit macros, and printk/hex dump utilities. It is built by the EFI Makefile through `CONFIG_UEFI_CPER_X86`.

## Integration Points
`cper.c` calls `cper_print_proc_ia()` for `CPER_SEC_PROC_IA` sections when x86 CPER decoding is configured. The decoded output appears in GHES/APEI error logs.

## Risks
Counts are encoded inside validation bits rather than explicit section bounds in this file, so callers must ensure payload size before dispatch and record parsing must avoid trusting firmware too far. Unknown GUIDs or context types should degrade to "unknown" output instead of failing.

## Test/Build Signals
Build signals are successful `CONFIG_UEFI_CPER_X86` compilation. Runtime signals include CPER logs for IA processor sections with decoded CPUID, error information structures, and register contexts. Useful tests include unknown error GUIDs, machine-check structures, and truncated records from the common dispatcher.
