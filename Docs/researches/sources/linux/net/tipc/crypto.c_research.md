# Research: sources/linux/net/tipc/crypto.c

## Purpose
`crypto.c` implements TIPC packet encryption, decryption, key lifecycle, key distribution, and rekeying when `CONFIG_TIPC_CRYPTO` is enabled. It wraps TIPC v2 messages in a TIPC encryption header, uses kernel AEAD `gcm(aes)` transforms, tracks TX and per-peer RX key state, and bridges asynchronous crypto completions back into bearer send and receive paths.

## Important APIs/data structures
- `struct tipc_crypto` is the TX or per-node RX crypto context. TX contexts have no `node`, own the ordered workqueue, maintain local key state, and distribute keys. RX contexts are tied to a `struct tipc_node`, track peer key state, and attach received session keys.
- `struct tipc_aead` owns or clones an AEAD key, per-CPU transform cursors, salt, mode, generation, users, sequence counter, and RCU/refcount lifetime.
- `struct tipc_key` packs pending, active, and passive key slots into two-bit fields. Slot `0` is the master key; slots `1..3` rotate session keys.
- `tipc_crypto_start()` and `tipc_crypto_stop()` allocate and tear down crypto contexts, stats, work items, workqueue, and keys.
- `tipc_crypto_xmit()` selects a pending, master, or active key, builds the encrypted header, invokes AEAD encryption, and returns either a transformed skb or async ownership.
- `tipc_crypto_rcv()` chooses RX keys, aligns unknown RX slots when possible, falls back to cloneable TX cluster keys, invokes AEAD decryption, and calls `tipc_crypto_rcv_complete()`.
- `tipc_crypto_key_init()`, `tipc_crypto_key_flush()`, `tipc_crypto_key_distr()`, `tipc_crypto_msg_rcv()`, and `tipc_crypto_rekeying_sched()` are the external key management surface declared in `crypto.h`.

## Control flow
Transmit starts in `tipc_crypto_xmit()`. If encryption is inactive, the original skb is left untouched. Otherwise the function prefers a pending key when probing or when the peer already advertises it, uses the master key for vital or grace-period traffic, and falls back to the active key. `tipc_ehdr_build()` pushes a `struct tipc_ehdr`, assigns the per-key or per-peer sequence number, records TX/RX key hints, and includes either prevnode or node ID metadata. `tipc_aead_encrypt()` extends the skb for alignment and auth tag, builds scatterlists and IV, holds the bearer and net namespace, then runs `crypto_aead_encrypt()`. Synchronous completion returns the skb to the caller; async completion sends via the bearer's media callback from `tipc_aead_encrypt_done()`.

Receive starts in `tipc_crypto_rcv()`, using the encrypted header's `tx_key`. For established peers, the matching RX active, pending, or passive slot is used; if the peer used an unexpected slot, `tipc_crypto_key_try_align()` can move an unused pending key into that slot. For new peers or master-key traffic, `tipc_crypto_key_pick_tx()` tries local cluster keys and may recursively clone the skb for another attempt. `tipc_aead_decrypt()` runs AEAD; `tipc_crypto_rcv_complete()` removes the encryption header and auth tag, validates the restored TIPC message, marks it decrypted, syncs key hints from the peer, and may clone a successful TX cluster key into the peer RX context.

Periodic `tipc_crypto_timeout()` advances TX/RX key states: pending keys become active after users stabilize, stale RX active/passive keys move or are freed, and debug commands are triggered through an overloaded `sysctl_tipc_max_tfms` value. Workqueue handlers distribute keys to peers, attach received session keys, and generate periodic replacement session keys.

## Dependencies
The file depends on the kernel crypto API (`crypto/aead.h`, `crypto/aes.h`, `crypto/rng.h`), TIPC message helpers from `msg.h`, bearer and node helpers via `crypto.h`, and broadcast transmit from `bcast.h`. It relies heavily on sk_buff manipulation, RCU, per-CPU storage, refcounts, delayed work, spin locks, net namespace references, and TIPC node reference helpers.

## Integration points
- Called from bearer/node transmit and receive paths through `tipc_crypto_xmit()` and `tipc_crypto_rcv()`.
- Encrypted key distribution uses `MSG_CRYPTO/KEY_DISTR_MSG` and re-enters normal TIPC unicast or broadcast xmit through `tipc_node_xmit()` and `tipc_bcast_xmit()`.
- Decrypted crypto messages are handed to `tipc_crypto_msg_rcv()` from link data input after `MSG_CRYPTO` has been marked decrypted.
- Peer key synchronization consumes encrypted-header fields populated by the remote TX path and updates local TX key users and per-peer send sequence state.
- Rekeying and peer key distribution run on the TX crypto ordered workqueue but use RX context work items.

## Risks
- Key state transitions combine RCU, refcounts, atomic user counters, spin locks, delayed work, and node references; races in cancellation or attach paths can leak keys or use stale node references.
- AEAD sequence wrap revokes keys; incorrect sequence ownership would risk nonce reuse, which is security critical for GCM.
- Fallback decryption with TX cluster keys and recursive skb cloning is subtle. Mismanaging `skb->next` or clone context could drop valid packets, double-free clones, or attach keys to the wrong RX context.
- Async completion owns skb, bearer, and net references. Missing a put/free on any error path can leak; premature release can use freed bearer or namespace memory.
- Key distribution embeds raw key material in `MSG_CRYPTO`; it must only be accepted after decryption and when key exchange is enabled.
- `sysctl_tipc_max_tfms` doubles as an operational limit and debug command trigger above `TIPC_MAX_TFMS_LIM`, so validation around that sysctl matters.

## Test/build signals
- Build coverage requires `CONFIG_TIPC_CRYPTO=y` or module paths that compile `crypto.c`; otherwise only guarded declarations exist.
- Useful static signals include sparse/lockdep for RCU protected pointers, refcount checks, and bitfield layout on endian variants.
- Runtime signals include crypto stats from the debug command path, kernel warnings for revoked keys, bad messages, failed rekeying, duplicate keys, and async failures.
- Functional tests should cover no-key startup, master-key grace traffic, per-node rekeying, key distribution to a single peer and broadcast peers, async crypto providers, corrupted auth tags, key slot realignment, and namespace/bearer teardown during async work.
