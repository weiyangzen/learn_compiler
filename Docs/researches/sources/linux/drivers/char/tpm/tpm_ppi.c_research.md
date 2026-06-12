# Research: sources/linux/drivers/char/tpm/tpm_ppi.c

## Purpose
- Implements the sysfs exposure of the ACPI Physical Presence Interface for TPM devices.
- Lets user space inspect pending requests, submit physical-presence operations, inspect firmware responses, and query operation policy tables.

## Important APIs and Data Structures
- `tpm_eval_dsm()` centralizes ACPI `_DSM` evaluation against the TPM PPI GUID.
- `tpm_show_ppi_request()`, `tpm_store_ppi_request()`, `tpm_show_ppi_response()`, and `tpm_show_ppi_transition_action()` implement the user-facing sysfs attributes.
- `cache_ppi_operations()` populates `ppi_operations_cache[]` once under `tpm_ppi_lock`.
- `tpm_add_ppi()` is the integration entry point that detects PPI support, caches the version string, and adds the attribute group to the chip.

## Control Flow
- When a TPM chip is created with an ACPI handle, `tpm_add_ppi()` checks for `_DSM` PPI support and appends the `"ppi"` sysfs attribute group.
- Reads of sysfs nodes evaluate the relevant `_DSM` function and format the returned integers or packages into human-readable text.
- Writes to `request` parse the user input differently based on the negotiated PPI version and invoke either `SUBREQ` or `SUBREQ2`.
- Operation policy tables are lazily cached the first time either `tcg_operations` or `vs_operations` is read.

## Dependencies
- Depends on ACPI `_DSM` support and TPM chip fields such as `acpi_dev_handle`, `ppi_version`, and `groups`.
- No direct bus transport dependency; this is a cross-cutting TPM core helper.

## Integration Points
- Invoked from TPM chip setup code elsewhere in the subsystem.
- Exposes sysfs attributes `version`, `request`, `transition_action`, `response`, `tcg_operations`, and `vs_operations`.
- Interprets several PPI revision variants and firmware quirks, including package versus buffer argument encoding.

## Risks
- ACPI firmware behavior is inconsistent across revisions, so the code contains compatibility branches that are easy to regress.
- The operation cache is global rather than per chip, which assumes one relevant PPI policy view across the system.
- `_DSM` return validation is defensive but still depends on firmware returning packages or integers in the expected shape.

## Test/Build Signals
- Build signal: no module registration here; the file contributes helper code to the TPM subsystem build.
- Runtime signal: sysfs presence under `ppi/` plus sensible version/request/response strings indicate correct integration.
- Fault signal: `_DSM` absence or malformed objects surface as `-ENXIO`, `-EFAULT`, or `-EPERM` from sysfs operations.
