# Research: sources/linux/tools/power/acpi/tools/acpidump/acpidump.h

## Purpose

`acpidump.h` is the shared header for the acpidump utility, declaring globals, action codes, limits, FADT size helpers, and cross-file table/file APIs.

## Important APIs and Data Structures

It defines global flags such as `gbl_summary_mode`, `gbl_verbose_mode`, `gbl_binary_mode`, `gbl_dump_customized_tables`, `gbl_do_not_dump_xsdt`, `gbl_output_file`, and `gbl_rsdp_base`. `struct ap_dump_action` records deferred command-line actions. Function declarations cover table dumping, validation, length calculation, output opening, binary writing, and file loading.

## Control Flow

The `_DECLARE_GLOBALS` macro makes `apmain.c` instantiate globals while other files see extern declarations. The action constants drive `apmain.c` dispatch into `apdump.c` and `apfiles.c`.

## Dependencies

It depends on ACPICA headers `acpi.h`, `accommon.h`, `actables.h`, and `acapps.h`.

## Integration Points

The header is the contract between acpidump option parsing, table retrieval/dumping, and file I/O modules.

## Risks

Global state makes the utility simple but non-reentrant. The fixed `AP_MAX_ACTIONS` and `AP_MAX_ACPI_FILES` bounds must be respected by option parsing and table enumeration.

## Test and Build Signals

Signals include all acpidump objects compiling against consistent globals and prototypes, and options setting the expected flags for summary, binary, custom table, and XSDT behavior.
