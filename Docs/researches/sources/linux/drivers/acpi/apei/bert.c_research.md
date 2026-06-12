# Research: sources/linux/drivers/acpi/apei/bert.c

## Purpose
This file implements Linux support for the ACPI Boot Error Record Table (BERT), which exposes hardware error records left over from a previous boot. Its job is to locate the BERT table late in boot, map the firmware-provided region safely, print a bounded subset of records to the kernel log, and clear consumed block-status fields.

## Important APIs/Data Structures
Important routines are `bert_print_all()`, `setup_bert_disable()`, `bert_check_table()`, and `bert_init()`. The main data structures are `struct acpi_table_bert`, `struct acpi_bert_region`, and `struct acpi_hest_generic_status`, with CPER helpers such as `cper_estatus_len()`, `cper_estatus_check()`, and `cper_estatus_print()` used to interpret status blocks.

## Control Flow
Boot-time flow starts with the `bert_disable` boot parameter hook, then reaches `bert_init()` via `late_initcall()`. Initialization exits early if ACPI is disabled, BERT was disabled by boot arg, or the table is absent; otherwise it fetches the ACPI BERT table, validates table and region lengths, registers the backing physical range through APEI resource helpers, maps the region cacheably, and calls `bert_print_all()`. The print loop walks status blocks until the region is exhausted or an invalid/truncated record is seen, prints only a capped number of suitably sized records to avoid console spam, clears each consumed `block_status`, and reports skipped/total counts before teardown.

## Dependencies
This file depends on ACPICA table lookup/put helpers, APEI resource request/release logic, ioremap/iounmap, and CPER status validation/printing helpers. It also depends on `cper_estatus_len()` from `apei-internal.h` to handle status blocks with or without raw-data payloads.

## Integration Points
BERT support is part of the base `apei.o` object and reuses the common resource-management layer from `apei-base.c`. Its output is intentionally only a bounded preview; the full raw data remains available through firmware table export under `/sys/firmware/acpi/tables/data/BERT`.

## Risks
This code reads firmware-owned physical memory very early in the RAS path, so length validation and capped printing are critical. The deliberate clearing of `block_status` after printing is also significant because BERT is a one-time-polled error source, so regressions here could cause repeated stale reporting or lost visibility into unprocessed records.

## Test/Build Signals
Key signals include correct handling of missing or malformed BERT tables, successful resource acquisition and cached mapping of the error region, bounded log output when records are oversized or numerous, and proper `bert_disable` boot-parameter behavior. A useful runtime check is that valid records are printed once and then suppressed on later reads because `block_status` was cleared.
