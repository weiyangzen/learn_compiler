# Research: sources/linux/net/tls/tls.h

## Purpose

`tls.h` is the internal header for kernel TLS. It describes cipher metadata, record state, software and device offload entry points, strparser helpers, sequence-number utilities, and TLS header/AAD construction helpers shared by TLS implementation files.

## Important APIs/Data Structures

- `struct tls_cipher_desc` describes per-cipher nonce, IV, key, salt, tag, record-sequence sizes and offsets, crypto algorithm name, offloadability, and crypto-info size.
- `tls_cipher_desc[]`, `TLS_CIPHER_MIN`, `TLS_CIPHER_MAX`, and `get_cipher_desc()` map UAPI cipher ids to descriptors.
- `crypto_info_iv()`, `crypto_info_key()`, `crypto_info_salt()`, and `crypto_info_rec_seq()` access variable-layout crypto info fields using descriptor offsets.
- `struct tls_rec` stores a software TLS record with plaintext/encrypted `sk_msg`, AEAD scatterlists, content type, AAD, IV, owning socket, and embedded AEAD request.
- Prototypes cover context lifecycle, protocol initialization, software TX/RX, device offload, fallback, strparser operations, record pushing, partial-record cleanup, and decrypt helpers.
- Inline helpers manage TLS record sequence arithmetic, IV XOR, TLS prepend/header generation, AAD generation, and strparser message access.

## Control Flow

TLS setup code creates a context, initializes `tls_prot_info` from crypto info and cipher descriptors, then installs software or device send/receive paths. Software paths use record allocation and strparser helpers. Device paths use real declarations when `CONFIG_TLS_DEVICE` is enabled and inline stubs returning `-EOPNOTSUPP` otherwise.

During record transmit, helpers build headers with `tls_fill_prepend()`, build AEAD AAD with `tls_make_aad()`, advance sequence numbers with `tls_advance_record_sn()`, and manage partial or pending open records. Receive paths use strparser helpers to expose full TLS records and identify mixed decrypted/encrypted SKBs.

## Dependencies

- Public TLS types from `<net/tls.h>` and `<net/tls_prot.h>`.
- `sk_msg`, scatterlist, AEAD, socket, and strparser-related kernel infrastructure.
- Conditional `CONFIG_TLS_DEVICE` controls whether device offload functions are real external symbols or stubs.

## Integration Points

- `tls_device.c` uses cipher descriptors, sequence helpers, prepend/AAD helpers, device declarations, fallback init, and partial-record helpers.
- `tls_device_fallback.c` uses cipher descriptors, crypto-info accessors, AAD construction, and `tls_get_record()` from device code.
- Base TLS software files use context lifecycle, software send/receive, strparser, and protocol helpers declared here.

## Risks

- Cipher descriptor offsets must match UAPI crypto-info layouts exactly.
- Sequence number overflow calls `tls_err_abort()`; incorrect sequence handling breaks record authentication and offload resync.
- TLS 1.2, TLS 1.3, and ChaCha20 nonce/header differences are encoded in shared inline helpers and must remain consistent.
- Device stubs must match real signatures to keep non-offload builds correct.

## Test/Build Signals

- Build with and without `CONFIG_TLS_DEVICE` validates both real declarations and stubs.
- Cipher setup tests should cover all descriptor-supported ciphers and reject out-of-range ids.
- TLS record tests should validate header fields, AAD contents, sequence increment/subtract behavior, and partial-record state.
