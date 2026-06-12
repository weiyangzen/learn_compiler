# Research: sources/linux/drivers/char/tpm/tpm2-sessions.c
## Purpose
This file implements optional TPM2 HMAC-authenticated and encrypted sessions for kernel-issued TPM traffic. Its main goal is to add integrity protection and optional parameter encryption over the TPM bus, while hiding the cryptographic details behind helper functions that integrate with existing `tpm_buf` command builders.

## Important APIs/Data Structures
- `struct tpm2_auth` stores the active session handle, nonces, salt, session key, passphrase, AES key material, command ordinal, and remembered object names.
- Public helpers include `tpm_buf_append_name()`, `tpm_buf_append_auth()`, `tpm_buf_append_hmac_session()`, `tpm_buf_fill_hmac_session()`, `tpm_buf_check_hmac_response()`, `tpm2_start_auth_session()`, `tpm2_end_auth_session()`, and `tpm2_sessions_init()`.
- Internal crypto helpers include `tpm2_KDFa()`, `tpm2_KDFe()`, `tpm_buf_append_salt()`, and the null-primary creation/parsing path.

## Control Flow
Initialization starts with `tpm2_sessions_init()`, which creates a deterministic NULL-hierarchy ECC primary, saves its context, and records its name/public point in the chip. When a command needs session protection, `tpm2_start_auth_session()` reloads that null key, starts a TPM HMAC session, derives the session key from caller and TPM nonces plus the salted ECDH secret, and stores the resulting `tpm2_auth` in `chip->auth`. Command builders then append names for authorization handles, append an HMAC session placeholder, finalize the HMAC once the full command is marshaled, and later verify/decrypt the response HMAC in `tpm_buf_check_hmac_response()`. If the session is not marked continue, it is flushed and freed at the end.

## Dependencies
- TPM2 protocol helpers from `tpm2-cmd.c` and `tpm2-space.c`.
- TPM buffer helpers from `tpm-buf.c`.
- Kernel crypto APIs for ECDH, SHA-256, HMAC-SHA256, AES-CFB, and random nonce generation.
- Feature-gated by `CONFIG_TCG_TPM2_HMAC`; many functions become stubs or are unused otherwise.

## Integration Points
- Used directly by `tpm2-cmd.c` for protected `PCR_Extend` and `GetRandom`.
- Relies on command-attribute metadata from `tpm2_get_cc_attrs_tbl()` when hashing handle areas and parameter sections.
- Exposes the `null_name` sysfs attribute through data stored on `struct tpm_chip`.

## Risks
- This is one of the most security-sensitive files in the subset; mistakes in name handling, cpHash/rpHash computation, or encryption offsets can silently break integrity guarantees.
- The initial `CreatePrimary` for the null key cannot itself be session protected, so the design explicitly accepts a bootstrap trust gap and documents it.
- Session state is stored per-chip in `chip->auth`; concurrent or misordered use paths must carefully avoid leaving stale sessions active.

## Test/Build Signals
- Full functionality exists only when `CONFIG_TCG_TPM2_HMAC` is enabled and the needed crypto algorithms are available.
- Runtime signals include session startup success, HMAC verification passing, and the `null_name` sysfs attribute being populated.
- Errors such as `HMAC check failed`, `null key integrity check failed`, or `command ... not found` are high-value diagnostics because they indicate either security failure or command-metadata drift.
