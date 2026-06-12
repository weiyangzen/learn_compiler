# Research: sources/linux/net/tls/tls_device_fallback.c

## Purpose

`tls_device_fallback.c` provides software encryption fallback for TLS TX device offload. It encrypts SKBs that cannot be sent through the originally offloaded device, supports retransmission/resync using saved TLS record metadata, and initializes the AEAD transform used by fallback.

## Important APIs/Data Structures

- `tls_validate_xmit_skb()` returns the original SKB when it is sent through the offloaded netdevice or a bond master, otherwise encrypts it in software.
- `tls_validate_xmit_skb_sw()` always software-encrypts through fallback.
- `tls_encrypt_skb()` exports direct software fallback encryption for an SKB.
- `tls_sw_fallback_init()` allocates and configures the AEAD transform for the offload context.
- Internal helpers build AEAD requests, copy TLS headers, generate AAD/IV, fill scatterlists from saved record fragments and the SKB payload, encrypt one or more records, rebuild SKB headers/checksums, and transfer socket accounting.

## Control Flow

The fallback path starts from transmit validation. If the SKB is still going to the offloaded device, `tls_validate_xmit_skb()` leaves it untouched. If not, `tls_sw_fallback()` computes TCP payload offset and length, allocates a scatterlist large enough for saved record fragments plus SKB data, and calls `fill_sg_in()` to find the TLS record for the TCP sequence through `tls_get_record()`.

`fill_sg_in()` determines how much prior record data is needed for crypto synchronization, pins saved record fragments, then appends the SKB payload as scatterlist input. `tls_enc_skb()` allocates an output SKB and temporary IV/AAD/sync/tag buffer, prepares output scatterlists, calls `tls_enc_records()` to encrypt all relevant records, copies headers from the original SKB, updates checksums when needed, and returns the encrypted SKB. The original SKB is consumed on success or freed on failure.

`tls_sw_fallback_init()` validates the cipher descriptor, allocates the named AEAD algorithm, sets the key from crypto info, and sets authentication tag size. It is called during device TX offload setup so fallback is ready before the socket transmit validator is installed.

## Dependencies

- TLS internals from `tls.h`, including cipher descriptors, crypto-info accessors, AAD helpers, and `tls_get_record()`.
- Crypto AEAD and scatterwalk APIs.
- TCP/IP checksum helpers for IPv4 and IPv6.
- SKB fragment reference helpers and socket write-memory accounting.

## Integration Points

- `tls_device.c` initializes fallback crypto and installs `tls_validate_xmit_skb` or `tls_validate_xmit_skb_sw` on sockets.
- Netdevice transmit validation calls fallback when packets leave through a non-offloaded path.
- Direct callers can use `tls_encrypt_skb()` for software encryption of a prepared offload SKB.

## Risks

- Fallback depends on accurate TLS record metadata from the TX offload list; missing or already-acked records can force packet drop and TCP retransmission.
- Scatterlist construction must balance fragment references on all error paths.
- Partial records spanning old and current SKB data require sync bytes and dummy tag output; length mistakes can corrupt TLS ciphertext.
- The function may run after user socket close, so it avoids assumptions about resources freed by socket close.
- Checksum and socket memory accounting updates must preserve networking invariants after replacing the SKB.

## Test/Build Signals

- Build requires `CONFIG_TLS_DEVICE` because this file is compiled with `tls_device.c`.
- Runtime tests should send offloaded TLS traffic across route/device changes that force fallback, through bonding, and after device down.
- Retransmission tests should validate `tls_get_record()` lookup, sync-size handling, and behavior when records were already acknowledged.
- Crypto setup tests should reject unsupported ciphers and report AEAD allocation/key/authsize failures.
