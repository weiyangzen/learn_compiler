# Research: sources/linux/drivers/char/tpm/eventlog/common.h
## Purpose
This header centralizes the shared eventlog declarations for the TPM subsystem. It exposes the seqfile readers used to publish logs and provides build-time stubs for the ACPI, OF, and EFI log-ingestion backends.

## Important APIs/Data Structures
- Declares `tpm1_ascii_b_measurements_seqops`, `tpm1_binary_b_measurements_seqops`, and `tpm2_binary_b_measurements_seqops`.
- Declares `tpm_read_log_acpi()`, `tpm_read_log_of()`, and `tpm_read_log_efi()`.
- Supplies inline `-ENODEV` stubs when `CONFIG_ACPI`, `CONFIG_OF`, or `CONFIG_EFI` are not enabled.

## Control Flow
The header itself has no runtime flow, but it determines compile-time dispatch behavior. Callers in `common.c` can always invoke the three reader functions in priority order; if a backend is not compiled in, the inline stub returns `-ENODEV` and the next backend is tried.

## Dependencies
- Includes `../tpm.h` to get `struct tpm_chip` and error-code context.
- Depends on config macros `CONFIG_ACPI`, `CONFIG_OF`, and `CONFIG_EFI` to choose real declarations versus stubs.

## Integration Points
- Included by all eventlog C files in this subset.
- Makes `eventlog/common.c` independent of preprocessor branches for backend availability.
- Provides the exported seq-ops declarations used when `securityfs` files are created.

## Risks
- Stub behavior relies on `-ENODEV` having the agreed meaning of "not present, try another source"; changing that convention elsewhere would break fallback ordering.
- Missing declaration updates here would cause link or compile failures once new eventlog backends are introduced.

## Test/Build Signals
- Compile signal is straightforward: this header lets `common.c` build under any ACPI/EFI/OF combination.
- The presence of inline stubs is itself a build signal that unsupported firmware sources are intentionally compiled out rather than conditionally referenced.
