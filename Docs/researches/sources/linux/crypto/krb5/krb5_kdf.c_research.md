# Research: sources/linux/crypto/krb5/krb5_kdf.c

## Purpose
- Implements shared Kerberos key-derivation helpers that are independent of any one enctype profile.
- Its main job is constructing PRF+ output streams and standard 5-byte usage constants for deriving Kc, Ke, and Ki from a transport key.

## Important APIs/Data Structures
- Exports `crypto_krb5_calc_PRFplus()` as a generic RFC4402 PRF+ helper and provides the subtree-internal `krb5_derive_Kc()`, `krb5_derive_Ke()`, and `krb5_derive_Ki()` functions.
- The important data structures are the transient `struct krb5_buffer` slices `T_series`, `Tn`, and `n_S`, plus the 5-byte usage-constant buffers ending in `KEY_USAGE_SEED_CHECKSUM`, `KEY_USAGE_SEED_ENCRYPTION`, or `KEY_USAGE_SEED_INTEGRITY`.

## Control Flow
- PRF+ allocates one scratch buffer holding concatenated `Tn` outputs and `n || S`, then repeatedly writes a big-endian counter into the prefix, calls the profile-specific `calc_PRF()`, appends each block to the series, and truncates to the requested output length.
- The Kc/Ke/Ki derivation helpers are thin wrappers that encode the usage number and the relevant one-byte seed selector, set the expected output length from the enctype descriptor, and delegate to the profile's `calc_K*` method.

## Dependencies
- Depends on each enctype profile implementing `calc_PRF`, `calc_Kc`, `calc_Ke`, and `calc_Ki` consistently with the Kerberos RFC for that family.
- Uses endian helpers, slab allocation, and the constants exposed through public Kerberos headers for usage-seed bytes.

## Integration Points
- Acts as shared support code called both by the public API layer and by profile-specific packaging helpers in `rfc3961_simplified.c` and related files.
- Its derivation functions keep usage-constant formatting consistent across all enctypes so higher layers do not need to know the per-profile key-derivation details.

## Risks
- The PRF+ scratch-buffer layout and repeated profile invocation depend on correct length arithmetic; any truncation or counter-format bug would derive wrong keys while still returning success.
- The helper functions trust the enctype descriptor's `Kc_len`, `Ke_len`, `Ki_len`, and `prf_len`; incorrect metadata there propagates directly into buffer sizing and output semantics.

## Test/Build Signals
- Successful linkage and use by the API/profile code are the main build signals.
- Runtime confidence comes from higher-level KRB5 selftests validating derived keys and PRF outputs against known vectors when enabled.
