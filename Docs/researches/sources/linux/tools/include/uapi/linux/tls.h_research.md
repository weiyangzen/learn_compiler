# Research: sources/linux/tools/include/uapi/linux/tls.h

## Purpose
This header defines the Linux kTLS userspace ABI for configuring TLS protocol versions, cipher contexts, and TX/RX control messages on sockets.

## Important APIs/Data Structures
Important constants include `TLS_TX`, `TLS_RX`, supported TLS versions, and cipher type identifiers for AES-GCM, AES-CCM, and ChaCha20-Poly1305 variants. Crypto info structures start with `struct tls_crypto_info` and extend into cipher-specific records carrying IV, key, salt, record sequence, and nonce material. Control-message constants include `TLS_SET_RECORD_TYPE`, `TLS_GET_RECORD_TYPE`, and record type values.

## Control Flow
There is no local implementation. Runtime flow is socket-based: set `TCP_ULP` to `"tls"`, pass crypto info with `setsockopt()` for `TLS_TX` or `TLS_RX`, and then exchange data while the kernel handles record encryption/decryption.

## Dependencies
It includes `<linux/types.h>` and relies on socket option integration from TCP/socket headers.

## Integration Points
It integrates with TCP ULP setup, OpenSSL or other TLS stacks that offload record processing, NIC TLS offload, and sendmsg/recvmsg control-message paths.

## Risks
Cipher structs contain raw keying material and fixed-size fields; incorrect lengths or sequence values can break security or interoperability. Kernel support varies by cipher and direction. ABI additions must preserve existing struct prefixes.

## Test/Build Signals
Build validation comes from kTLS-capable applications. Runtime tests should configure loopback TLS TX/RX, verify record type control messages, and check unsupported cipher/version errors.
