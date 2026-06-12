# Research: sources/linux/kernel/module_signature.c

## Purpose
This file validates the fixed metadata trailer for appended module signatures. It checks that the trailer is structurally sane before higher-level PKCS#7 verification consumes it.

## Important APIs/Data Structures
The single API is `mod_check_sig(const struct module_signature *ms, size_t file_len, const char *name)`. It reads fields from `struct module_signature`: big-endian `sig_len`, `id_type`, `algo`, `hash`, signer length, key ID length, and padding bytes.

## Control Flow
`mod_check_sig()` first ensures the declared signature length fits before the trailer in the file. It then requires `id_type` to be `MODULE_SIGNATURE_TYPE_PKCS7`. Finally, it rejects any non-zero legacy or reserved metadata fields. A fully sane trailer returns 0.

## Dependencies
The file depends on errno definitions, printk, module signature format definitions, and byte-order conversion. It does not perform cryptographic verification itself.

## Integration Points
`signing.c` calls `mod_check_sig()` from `mod_verify_sig()` after copying the trailer from the end of a candidate module. Successful structural validation is followed by `verify_pkcs7_signature()`.

## Risks
The bounds check prevents a signature length from covering the entire file or underflowing around the trailer. Reserved-field rejection prevents ambiguous interpretation of unsupported signature metadata. This file only validates format, so security depends on the caller performing cryptographic verification.

## Test/Build Signals
Malformed signature trailers should produce `-EBADMSG` or `-ENOPKG` and log format errors. Valid PKCS#7 trailers proceed to cryptographic verification in `signing.c`.
