# Research: sources/linux/security/integrity/ima/ima_modsig.c

## Purpose
This file adds IMA support for module-style appended PKCS#7 signatures, allowing appraisal and measurement of signatures embedded at the end of file buffers.

## Important APIs/data structures
- `struct modsig` stores the parsed PKCS#7 message, hash algorithm, computed digest, digest size, and raw PKCS#7 bytes.
- `ima_read_modsig()` parses an appended module signature from a buffer.
- `ima_collect_modsig()` supplies detached file data to PKCS#7 code and retrieves the signature digest.
- `ima_modsig_verify()` verifies the PKCS#7 message against a keyring.
- `ima_get_modsig_digest()` and `ima_get_raw_modsig()` expose digest/signature data for appraisal/templates.
- `ima_free_modsig()` releases parsed signature state.

## Control flow
Parsing checks the module signature marker at the buffer end, validates the module signature header, allocates a flexible `modsig`, parses the PKCS#7 payload, and saves raw signature bytes. Collection subtracts marker/header/signature length from the buffer size, supplies only signed file contents to PKCS#7, and asks PKCS#7 for the digest. Verification delegates to `verify_pkcs7_message_sig()`.

## Dependencies
The file depends on module signature format helpers, PKCS#7 parser/verification, asymmetric key support, and IMA hook names for validation context.

## Integration points
`ima_main.c` reads modsig data when policy allows it. `ima_appraise.c` can verify modsig signatures against IMA or platform keyrings. Template fields can include raw modsig data or digest information.

## Risks
The file hash used for modsig verification excludes the appended signature, unlike normal IMA file hashes. Incorrect size arithmetic would verify the wrong bytes. The hash algorithm remains unknown until PKCS#7 digest collection succeeds.

## Test/build signals
Build requires `CONFIG_IMA_APPRAISE_MODSIG`. Tests should verify signed module-style buffers, missing marker handling, invalid PKCS#7 rejection, platform keyring fallback for kexec, and template output for modsig-enabled formats.
