# Research: sources/linux/drivers/platform/cznic/turris-signing-key.c

## Purpose
This helper module defines a Linux key type and global keyring for Turris device-specific signing keys. Device drivers can create keys that expose public-key read/query operations and delegate signing to hardware-specific callbacks.

## Important APIs/Data Structures
The key type is named `turris-signing-key`. The global keyring is `.turris-signing-keys`. The exported API is `devm_turris_signing_key_create`, which creates a built-in persistent key under the keyring and associates a `struct turris_signing_key_subtype` plus device pointer with it.

## Control Flow
Module init registers the key type and allocates the global keyring. Device drivers call `devm_turris_signing_key_create`; it creates a key, stores the device in payload data, assigns the subtype under RCU, and registers a devm cleanup action that unlinks and puts the key. Module exit drops the keyring and unregisters the type.

Key operations describe and read the public key through subtype callbacks. Asymmetric query validates encoding/hash parameters and reports sign support, key size, data size, and signature size. The asymmetric operation handler accepts only signing, checks exact input/output sizes, and calls the subtype's `sign` callback.

## Dependencies
The file depends on Linux keyrings, asymmetric key operation hooks, sequence-file description, RCU key payload access, device-managed cleanup, and `linux/turris-signing-key.h`.

## Integration Points
The Turris Omnia MCU keyctl feature creates a key with this helper, supplying MCU-specific public-key and signing callbacks. Userspace interacts through keyctl and can find keys in the global keyring.

## Risks
The read callback copies `public_key_size` bytes even when `buflen` was reduced, which appears inconsistent with the preceding clamp and should be reviewed. The key payload stores a raw device pointer in `payload.data[1]`, so lifetime depends on devm cleanup and key release ordering. Only raw encoding and the subtype's hash algorithm are accepted.

## Test/Build Signals
Build with `CONFIG_TURRIS_SIGNING_KEY`. Test key type registration failure paths, keyring allocation failure, key creation and devm cleanup, key description/read, asymmetric query parameter validation, unsupported operations, exact size checks, and integration with the MCU keyctl subtype.
