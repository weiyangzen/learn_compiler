# Research: sources/linux/security/keys/trusted-keys/trusted_tpm1.c

## Purpose
Implements TPM-backed trusted-key operations for TPM 1.x and dispatches TPM 2 operations shared with `trusted_tpm2.c`. It parses trusted-key TPM options, manages TPM sessions and HMACs for TPM 1.x seal/unseal, performs PCR locking, and registers the TPM provider.

## Important APIs and Data Structures
- Global `chip` stores the default TPM chip; `digests` stores PCR extend digests for allocated banks.
- `struct osapsess` and `struct tpm_digests` support TPM 1.x authorization sessions and HMAC computation.
- `trusted_key_tpm_ops` exposes migratable-by-default init/seal/unseal/get_random/exit callbacks.
- `getoptions()` parses `keyhandle`, `keyauth`, `blobauth`, `pcrinfo`, `pcrlock`, `migratable`, `hash`, `policydigest`, and `policyhandle`.
- `trusted_tpm_seal()` and `trusted_tpm_unseal()` choose TPM 1.x or TPM 2 implementation based on `tpm_is_tpm2(chip)`.

## Control Flow
Initialization gets the default TPM chip, allocates PCR digest descriptors, and registers `key_type_trusted`. For TPM 1.x sealing, the code creates an OSAP session, computes encrypted authorization and command HMAC, sends `TPM_ORD_SEAL`, validates response HMAC, and stores the sealed blob. Unsealing opens OIAP sessions, builds `TPM_ORD_UNSEAL`, checks response HMACs, and extracts the key plus migratable flag. For TPM 2, control is delegated to `tpm2_seal_trusted()` and `tpm2_unseal_trusted()`.

## Dependencies
Depends on TPM core APIs, TPM command buffer helpers, SHA-1/HMAC helpers, hash info, parser helpers, key type registration, and TPM 2 helpers declared in `keys/trusted_tpm.h`.

## Integration Points
Selected by `trusted_core.c` as source `tpm`. `trusted_tpm2.c` relies on option parsing and provider registration from this file. PCR lock requires `CAP_SYS_ADMIN` and calls `tpm_pcr_extend()`.

## Risks
TPM 1.x code manually builds binary command buffers and validates offsets, so endian and size mistakes are high impact. Authorization data and key material must remain scrubbed. TPM 2 options are accepted in the same parser but must be rejected on TPM 1.x. PCR lock changes TPM state and may make sealed keys inaccessible.

## Test/Build Signals
Requires `CONFIG_TRUSTED_KEYS_TPM` and a TPM. Tests should include TPM 1.x and TPM 2 `new/load/update`, option parsing failures, `pcrlock` privilege checks, `blobauth` password/hash forms, and provider init behavior when no TPM is present.
