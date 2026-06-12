# Research: sources/linux/include/linux/nvme-keyring.h

## Purpose
`nvme-keyring.h` declares NVMe TLS PSK keyring helpers. It lets NVMe code refresh, discover, identify, and look up TLS pre-shared keys when `CONFIG_NVME_KEYRING` is enabled, and provides safe stubs otherwise.

## Important APIs/Data Structures
- `nvme_tls_psk_refresh()` installs or updates a TLS PSK for host NQN, subsystem NQN, HMAC ID, key data, and digest.
- `nvme_tls_psk_default()` finds the default PSK serial for a host/subsystem pair.
- `nvme_keyring_id()` returns the NVMe keyring serial.
- `nvme_tls_key_lookup()` resolves a key serial to a `struct key *`.

## Control Flow
NVMe authentication or TLS setup code derives or obtains PSK data, refreshes the configured keyring entry, then later looks up the key by serial when establishing a secure transport connection. When keyring support is disabled, calls return `-ENOTSUPP` error pointers or zero serial IDs.

## Dependencies
The header depends on `linux/key.h` and key serial types. It is conditionally compiled by `CONFIG_NVME_KEYRING` and pairs with authentication helpers in `nvme-auth.h`.

## Integration Points
NVMe TCP/TLS and NVMe authentication flows use this interface to persist or retrieve TLS PSKs. The Linux key retention service is the underlying storage and lifetime mechanism.

## Risks
Disabled-keyring stubs must be handled by callers, especially `ERR_PTR(-ENOTSUPP)`. Secret material should not be logged or retained beyond keyring ownership. Host/subsystem NQN matching must be consistent or default lookup can return no usable key.

## Test/Build Signals
Build both `CONFIG_NVME_KEYRING=y/m` and disabled configurations. Runtime tests should refresh a PSK, retrieve the keyring ID, look up the key by serial, query defaults, and verify disabled builds gracefully return unsupported results.
