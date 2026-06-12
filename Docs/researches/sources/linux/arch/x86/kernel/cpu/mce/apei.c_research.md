# Research: sources/linux/arch/x86/kernel/cpu/mce/apei.c

## Purpose
This file bridges the x86 MCE subsystem with ACPI APEI facilities. It converts GHES/CPER-reported memory or SMCA errors into MCE-style records for existing Linux error consumers and stores fatal MCEs in ERST persistent storage for retrieval after reboot.

## Important APIs/data structures
- `apei_mce_report_mem_error()`: synthesizes an `mce_hw_err` from a CPER memory error section.
- `apei_smca_report_x86_error()`: converts a CPER processor-context register array into an SMCA-backed `struct mce`.
- `apei_write_mce()`, `apei_read_mce()`, `apei_check_mce()`, `apei_clear_mce()`: persistent storage helpers backed by ERST.
- Packed `struct cper_mce_record`: ERST record format combining CPER headers and a Linux `struct mce`.

## Control flow
For GHES memory errors, `apei_mce_report_mem_error()` validates the physical address, derives an address granularity from the mask when available, synthesizes a machine-check status/misc pair describing a memory read error, escalates the status based on GHES severity, and logs it through `mce_log()`.

For SMCA processor records from BERT or similar sources, `apei_smca_report_x86_error()` validates that the CPU supports SMCA, verifies the starting MSR address and array size, maps the LAPIC ID to a possible CPU, prepares an `mce_hw_err`, reconstructs the bank number, and copies as many SMCA registers as are present into the Linux record before logging it.

Fatal persistence is handled by `apei_write_mce()`, which wraps a `struct mce` inside a CPER record and writes it to ERST. Retrieval walks ERST record IDs until it finds a matching creator GUID, copies the saved `struct mce`, and allows later clearing.

## Dependencies
- ACPI APEI/ERST/GHES/CPER infrastructure.
- Shared MCE record-preparation and logging helpers from `internal.h`.
- CPU topology data to map LAPIC IDs to Linux CPUs for SMCA records.

## Integration points
- Consumed by GHES/APEI paths to funnel firmware-first corrected errors into the MCE ecosystem.
- Used by `core.c` panic handling to persist fatal records.
- Used by `dev-mcelog.c` to expose previous-boot persistent records to userspace.

## Risks
- The code fabricates MCE semantics from CPER data; incorrect status or misc synthesis can mislead downstream consumers like page offlining.
- SMCA record reconstruction depends on strict register-layout assumptions and LAPIC-ID-to-CPU mapping.
- Persistent record handling must avoid duplication and stale record retention across reboots.

## Test/build signals
- Build signals: compiled only with `CONFIG_ACPI_APEI`.
- Runtime signals: previous-boot records visible through `/dev/mcelog`, successful memory offlining from GHES-reported corrected errors, and absence of ERST read/write failures.
