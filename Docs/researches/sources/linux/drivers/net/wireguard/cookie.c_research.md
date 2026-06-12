# Research: sources/linux/drivers/net/wireguard/cookie.c

## Purpose
`cookie.c` implements WireGuard's handshake MAC and cookie mechanism used for stateless responder validation and rate-limited cookie replies. It computes MAC1/MAC2 values, rotates responder cookie secrets, creates encrypted cookie messages, and consumes cookie replies from peers.

## Important APIs/data structures
It operates on `struct cookie_checker` and `struct cookie` from `cookie.h`. `precompute_key()` derives MAC1 and cookie-encryption keys from public keys and fixed labels using BLAKE2s. `compute_mac1()` and `compute_mac2()` hash handshake messages up to the MAC fields. `make_cookie()` derives a cookie from responder secret plus packet source IP and UDP source port. Public APIs initialize cookie state, precompute keys, validate packet MACs, add MACs to outgoing messages, create cookie replies, and consume encrypted cookie replies.

## Control flow
Responder initialization creates a random secret and lock. Device and peer key precomputation updates MAC/cookie keys when identities are known. On receive, `wg_cookie_validate_packet()` verifies MAC1, optionally derives the source-address cookie and verifies MAC2, then applies ratelimiter checks before returning a `cookie_mac_state`. On send, `wg_cookie_add_mac_to_packet()` writes MAC1, remembers it for decrypting future cookie replies, and writes MAC2 if a valid recent cookie exists. `wg_cookie_message_create()` derives the peer-address cookie and encrypts it with XChaCha20-Poly1305 using MAC1 as associated data. `wg_cookie_message_consume()` finds the peer by receiver index, decrypts the cookie response with the last sent MAC1, and stores a valid cookie on success.

## Dependencies
The file depends on WireGuard peer/device/message/index/ratelimiter/timer APIs, BLAKE2s, XChaCha20-Poly1305, crypto constant-time comparison, random number generation, rw semaphores, skb IP/IPv6/UDP headers, and net namespace access for ratelimiting.

## Integration points
Handshake receive paths call validation to decide whether to accept, reject, or send a cookie reply. Handshake send paths call MAC addition. Cookie response handling integrates with the index hashtable and peer lifetime management.

## Risks
Message length assumptions require the MAC structure to be at the end of each handshake message. Secret rotation and cookie validity use coarse boot time and must match WireGuard timing constants. Cookie derivation depends on skb protocol and UDP header availability. Locking is split between checker secret locks and peer latest-cookie locks, so lock ordering should remain stable.

## Test/build signals
Signals include successful crypto API linkage, valid MAC1/MAC2 generation, cookie reply encryption/decryption interoperability, ratelimiter state transitions, secret rotation after max age, and no peer reference leaks from cookie message consumption.
