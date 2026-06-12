# Research: sources/linux/drivers/nvme/common/keyring.c

## Purpose
`common/keyring.c` implements a global NVMe keyring and a `psk` key type for NVMe/TCP TLS pre-shared keys.

## Important APIs/Data Structures
- Exported APIs include `nvme_keyring_id()`, `nvme_tls_key_lookup()`, `nvme_tls_psk_refresh()`, and `nvme_tls_psk_default()`.
- `nvme_tls_psk_key_type` defines the `psk` key type using user-key parsing/storage operations and a custom match function.
- `nvme_tls_psk_prio[]` encodes PSK selection priority by retained/generated state, version, and SHA-384/SHA-256 cipher preference.

## Control Flow
Module init allocates the `.nvme` keyring and registers the `psk` key type. Lookup builds an NVMe PSK identity from host NQN, subsystem NQN, hash/cipher, version, and generated/retained state, then searches the selected keyring. Refresh creates or updates a generated version-1 key, sets permissions and a one-hour timeout, and returns the key. Default selection walks the priority table and returns the first matching key serial.

## Dependencies
The file depends on Linux keyrings, user key type helpers, seq_file descriptions, NVMe/TCP TLS cipher identifiers, and NVMe keyring public declarations.

## Integration Points
Host authentication secure concatenation inserts generated TLS PSKs through `nvme_tls_psk_refresh()`. NVMe/TCP TLS setup can use `nvme_tls_psk_default()` and `nvme_tls_key_lookup()` to select and validate PSKs.

## Risks
Identity formatting is the ABI between user-managed keys and kernel lookup; mismatched spacing, digest inclusion, or version/hash fields result in missing keys. Revoked and invalidated keys are rejected by serial lookup but ordinary search priority depends on key descriptions.

## Test/Build Signals
Signals include module init/exit, key type registration, creating `psk` keys in `.nvme`, retained/generated priority lookup, timeout behavior on refreshed keys, and error returns for revoked or missing key IDs.
