# Research: sources/linux/include/linux/digsig.h

## Purpose
This header declares a digital signature verification interface used by kernel components that validate signatures against a keyring.

## Important APIs/Data Structures
`enum pubkey_algo` currently identifies `PUBKEY_ALGO_RSA`. `enum digest_algo` identifies SHA-1, SHA-256, SHA-384, and SHA-512 digest algorithms. `struct pubkey_hdr` and `struct signature_hdr` describe serialized public-key and signature metadata. `digsig_verify()` verifies a signature and digest through a `struct key` keyring.

## Control Flow
Callers pass a keyring, signature bytes, digest bytes, and digest length to `digsig_verify()`. When digital signature support is configured in, the implementation performs lookup and cryptographic verification; otherwise the inline stub returns `-EOPNOTSUPP`.

## Dependencies
The interface depends on the kernel key retention service and cryptographic hash/public-key support supplied by the implementation side.

## Integration Points
It is used by integrity or module-like consumers that already have a digest and need to validate it against trusted keys.

## Risks
Callers must supply a digest matching the algorithm encoded by the signature header. Disabled configuration returns an operational error, so callers must handle unsupported verification separately from invalid signatures.

## Test/Build Signals
Build signals include configurations with and without signature support. Runtime tests should cover valid signatures, wrong digest algorithms, malformed signature headers, missing keys, and the `-EOPNOTSUPP` stub path.
