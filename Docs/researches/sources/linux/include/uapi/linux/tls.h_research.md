# Research: sources/linux/include/uapi/linux/tls.h

## Purpose
This header exports the socket option and metadata ABI for kernel TLS. It lets userspace install transmit and receive crypto material, inspect TLS offload configuration, and tune TLS-related socket behavior.

## Important APIs/Data Structures
Socket option IDs include `TLS_TX`, `TLS_RX`, `TLS_TX_ZEROCOPY_RO`, `TLS_RX_EXPECT_NO_PAD`, and `TLS_TX_MAX_PAYLOAD_LEN`. Version macros cover TLS 1.2 and TLS 1.3. Cipher IDs and size constants cover AES-GCM, AES-CCM, ChaCha20-Poly1305, SM4, and ARIA. `struct tls_crypto_info` is the common prefix, followed by cipher-specific `tls12_crypto_info_*` layouts. `TLS_INFO_*` attributes expose netlink-style status values, and `TLS_CONF_*` classifies software and hardware offload.

## Control Flow
Userspace selects a TLS version and cipher, fills the matching crypto-info structure, and passes it through socket options for TX or RX. Later status queries report negotiated configuration and offload mode.

## Dependencies
It depends on `linux/types.h` for `__u16` and related fixed ABI types.

## Integration Points
The header is used by networking stacks, TLS offload setup code, diagnostics, and sendfile-based zerocopy paths.

## Risks
Cipher-specific structures must match exact key, IV, salt, tag, and record-sequence sizes. Mixing versions or cipher IDs with the wrong layout can misconfigure sockets or fail validation.

## Test/Build Signals
Build checks should include userspace programs that include the header and size the crypto structs. Runtime signals include successful `setsockopt` for supported ciphers and accurate TLS info reporting.
