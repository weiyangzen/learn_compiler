# Research: sources/linux/certs/blacklist.c

## Purpose
Implements the system blacklist keyring used to reject blacklisted hashes and revoked certificates during kernel trust validation, especially for signed modules and PKCS#7 verification paths.

## Important APIs/Data Structures
- Key type and lifecycle: `key_type_blacklist`, `blacklist_init()`, `blacklist_key_instantiate()`, `blacklist_key_update()`.
- Query/update helpers: `mark_hash_blacklisted()`, `is_hash_blacklisted()`, `is_binary_blacklisted()`.
- Revocation support: `add_key_to_revocation_list()`, `is_key_on_revocation_list()`, `load_revocation_certificate_list()`.
- Validation helpers: `blacklist_vet_description()`, `get_raw_hash()`, `mark_raw_hash_blacklisted()`.
- Global state: `blacklist_keyring`, `blacklist_hashes[]`.

## Control Flow
At init time, the file registers a custom `blacklist` key type, allocates a restricted `.blacklist` keyring, and inserts each compiled-in hash from `blacklist_hashes[]`. Blacklist descriptions are constrained to `tbs:` or `bin:` prefixes followed by lowercase even-length hex strings up to 128 characters. Built-in entries bypass PKCS#7 authentication, but optional runtime additions can be authenticated against the builtin trusted keyring when `CONFIG_SYSTEM_BLACKLIST_AUTH_UPDATE` is enabled. Query helpers normalize binary hashes into the textual key description and then perform keyring searches, mapping found entries to rejection errors. When revocation-list support is enabled, compiled-in X.509 revocation certs are loaded into the same keyring and PKCS#7 trust validation can explicitly reject signatures chained to revoked keys.

## Dependencies
- Kernel keyring APIs, asymmetric keys, PKCS#7 verification, hex conversion, and revocation certificate blobs.
- `blacklist.h` for the external hash-list declaration and type enum.
- Optional linkage to `system_keyring.c` trust verification via `verify_pkcs7_signature()`.

## Integration Points
- Provides exported blacklist queries used by other security subsystems.
- Shares trust infrastructure with the builtin trusted keyring and PKCS#7 validator.
- Consumes generated data from `blacklist_hashes.c` and `revocation_certificates.S`.

## Risks
- Initialization failure is treated as fatal via `panic()`, reflecting how security-critical the blacklist is.
- Runtime-updated blacklist keys depend on optional PKCS#7 authentication support; without it, only built-in hashes are expected.
- The textual hash encoding must remain consistent with the AWK validator and generated include file or builds/runtime will diverge.

## Test/Build Signals
- Build signals depend on keyring, PKCS#7, and revocation-list configs.
- Runtime tests should cover built-in hash insertion, duplicate hash handling, `bin:` vs `tbs:` queries, authenticated runtime updates, and revoked certificate rejection.
