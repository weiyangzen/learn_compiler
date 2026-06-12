# Research: sources/linux/net/tipc/crypto.h

## Purpose
`crypto.h` is the public interface and wire-format definition for TIPC crypto support. It is compiled only under `CONFIG_TIPC_CRYPTO` and declares encryption modes, AES-GCM constants, the encrypted TIPC header layout, crypto lifecycle APIs, key APIs, and helper accessors for key generation/mode fields in TIPC messages.

## Important APIs/data structures
- `TIPC_EVERSION` defines encrypted-message format version `7`.
- AES-GCM constants define supported AES key lengths, salt size, IV size, auth tag size, and encrypted-message overhead.
- The crypto mode enum defines `CLUSTER_KEY` and `PER_NODE_KEY`.
- `struct tipc_ehdr` is the encrypted-message header. It stores version, original user class, destination-known bit, TX key slot, peer RX active slot, keepalive/master/nokey hints, sequence number, and either prevnode address or node ID for `LINK_CONFIG`.
- `EHDR_SIZE`, `EHDR_CFG_SIZE`, `EHDR_MIN_SIZE`, `EHDR_MAX_SIZE`, and `EMSG_OVERHEAD` size the encrypted header and auth tag.
- Declared functions include context start/stop, timeout processing, xmit/receive encryption paths, key init/flush/distribution, crypto-message receive, rekey scheduling, key validation, and encrypted-header validation.
- `msg_key_gen()`, `msg_set_key_gen()`, `msg_key_mode()`, and `msg_set_key_mode()` pack key generation and key mode into word 4 of a TIPC message.

## Control flow
The header itself has no runtime flow, but it defines the contract used by `crypto.c` and callers. Transmit code calls `tipc_crypto_xmit()` with skb, bearer, media destination, and optional destination node. Receive code validates `struct tipc_ehdr` with `tipc_ehdr_validate()` before invoking `tipc_crypto_rcv()`. Node or timer paths call `tipc_crypto_timeout()` to advance key state, and netlink/key-management paths call key initialization, distribution, and rekey scheduling functions.

## Dependencies
The header includes `core.h`, `node.h`, `msg.h`, and `bearer.h`, so consumers see TIPC core types, node references, message helpers, bearer structures, `struct tipc_aead_key`, `struct tipc_crypto`, and sk_buff-related declarations. It relies on endian bitfield macros to define `struct tipc_ehdr` correctly.

## Integration points
- `link.c` uses `EMSG_OVERHEAD` to compute encrypted maximum segment size and passes decrypted `MSG_CRYPTO` packets to crypto receive handling.
- Bearer/node transmit code uses the xmit API before media send.
- Receive demultiplexing uses encrypted-header validation before normal TIPC message validation.
- Netlink or sysctl code supplies `struct tipc_aead_key` material and calls validation/init/rekey entry points.

## Risks
- The bitfield layout in `struct tipc_ehdr` is ABI-sensitive. Any field movement changes wire compatibility.
- `EHDR_CFG_SIZE` differs from `EHDR_SIZE` for `LINK_CONFIG`; callers must compute header size using the user field rather than a fixed value.
- The message word 4 key fields overlap with other potential message metadata; callers must use the helpers consistently.
- Because the whole header is guarded by `CONFIG_TIPC_CRYPTO`, files that include it must tolerate the feature being disabled.

## Test/build signals
- Compile with and without `CONFIG_TIPC_CRYPTO` to catch guarded API misuse.
- Unit or packet tests should validate encrypted-header size calculations for ordinary messages and `LINK_CONFIG`.
- Interop tests should verify the `TIPC_EVERSION` and bitfield encoding on little-endian and big-endian configurations.
