# Research: sources/linux/security/integrity/platform_certs/load_powerpc.c
## Purpose
This powerpc loader imports secure-variable certificate databases and revocation databases into integrity keyrings and blacklist infrastructure.

## Important APIs/Data Structures
- `load_powerpc_certs()` is registered as a `late_initcall`.
- `get_cert_list()` reads named secure variables via `secvar_ops`.
- The `extract_esl` macro skips any implementation-specific prefix before parsing EFI Signature List data.

## Control Flow
The loader verifies that `secvar_ops` exists and reports a supported format. PLPKS formats use an eight-byte timestamp offset. It reads `db`, `dbx`, `trustedcadb`, and `moduledb`, tolerates absent variables, propagates read errors for early variables, strips the offset, and parses each ESL with the appropriate handler lookup.

## Dependencies
The file depends on powerpc secure boot and secure variable APIs, EFI signature-list parsing, shared keyring handlers, and integrity keyring functions.

## Integration Points
`db` feeds the platform keyring, `dbx` feeds blacklist/revocation handlers, `trustedcadb` feeds the machine keyring, and `moduledb` feeds the secondary keyring.

## Risks
Only known secure variable formats are accepted; new firmware formats require code changes. Offset handling is format-sensitive and can corrupt parsing if applied incorrectly. Some later variable read errors are logged without immediate return, so the final `rc` can reflect the last parse/read issue.

## Test/Build Signals
Signals include supported-format detection for OPAL/PLPKS, absent variables logging without panic, successful ESL parsing for each database, and correct timestamp offset behavior for PLPKS authenticated variables.
