# Research: sources/linux/drivers/firmware/efi/cper-arm.c

## Purpose
This file decodes and prints ARM processor sections from UEFI Common Platform Error Records. It turns CPER ARM processor error info, context info, and vendor-specific trailing bytes into structured kernel log output.

## Important APIs/Data Structures
The main exported entry point is `cper_print_proc_arm()`. It consumes `struct cper_sec_proc_arm`, `struct cper_arm_err_info`, and `struct cper_arm_ctx_info` records. String tables describe ARM register context types, transaction types, cache/TLB/bus operations, participation types, and address spaces.

## Control Flow
`cper_print_proc_arm()` validates section length against error-info count, prints validated processor fields, iterates error-info records, converts error-type bitmaps with `cper_bits_to_str()`, and calls `cper_print_arm_err_info()` for bitfield interpretation. It then walks aligned context-info records and prints any trailing vendor data.

## Dependencies
Dependencies include CPER structure definitions, ACPI/GHES headers, RAS tracing definitions, DMI headers, printk/hex dump helpers, and generic CPER string conversion from `cper.c`.

## Integration Points
`cper.c` dispatches ARM processor sections to this file when `CONFIG_ARM` or `CONFIG_ARM64` is enabled and a section GUID matches `CPER_SEC_PROC_ARM`. The resulting logs supplement GHES/APEI error handling.

## Risks
Firmware-provided lengths and counts are untrusted. Context records use variable-size, 16-byte-aligned payloads, so bounds checks must prevent overreads. Vendor-specific error types intentionally skip generic bit decoding.

## Test/Build Signals
Build coverage comes from `CONFIG_UEFI_CPER_ARM`. Runtime signals are CPER logs for ARM processor sections with decoded MIDR, MPIDR, error info, and context dumps. Malformed-record tests should trigger length warnings rather than memory faults.
