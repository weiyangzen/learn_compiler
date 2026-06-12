# Research: sources/linux/include/crypto/if_alg.h

## Purpose
This header defines the kernel-side support structures for the AF_ALG userspace crypto socket interface. It bridges socket operations to crypto API transforms, scatterlists, asynchronous requests, and per-socket accounting.

## Important APIs and Data Structures
`struct alg_sock` embeds `struct sock` first and stores parent socket, algorithm type, private transform data, and key reference counters. `struct af_alg_type` is the algorithm-family vtable with bind, release, setkey, entropy, accept, nokey accept, and authsize hooks plus protocol operations. `struct af_alg_ctx` tracks queued TX scatterlists, IV/state, AEAD associated data length, crypto wait state, send/receive accounting, continuation flags, and in-flight AIO. `struct af_alg_async_req` carries AIO state plus either an AEAD or skcipher request.

## Control Flow
AF_ALG implementations register an `af_alg_type`, bind creates private algorithm state, and accept creates operation sockets. `af_alg_sendmsg()` builds TX scatterlists and metadata; recv paths allocate `af_alg_async_req`, collect RX scatterlists with `af_alg_get_rsgl()`, submit crypto requests, then complete through `af_alg_async_cb()` or synchronous wait handling. Buffer helpers gate writes and reads using socket buffer limits and `ctx->used` / `ctx->rcvused`.

## Dependencies
The header depends on Linux sockets, scatterlists, completions, atomic counters, `linux/if_alg.h`, AEAD, skcipher, and crypto wait helpers. It also assumes page-sized scatterlist chunks via `ALG_MAX_PAGES` and `MAX_SGL_ENTS`.

## Integration Points
Algorithm-specific AF_ALG modules plug into this interface for skcipher, AEAD, hash, RNG, and related user-visible crypto operations. The socket layer calls release, accept, poll, sendmsg, and recv setup helpers, while crypto completion callbacks feed back into AIO and socket wakeups.

## Risks
The code surface is sensitive to user-controlled buffer sizes, page pinning, scatterlist lifetime, and async completion races. Incorrect accounting can permit excess kernel allocation or stalled sockets. The embedded union requires request sizes to leave room for trailing per-algorithm context, and nokey accept handling must not expose operations before key setup.

## Test and Build Signals
Build coverage comes from AF_ALG-enabled crypto configurations and users of `crypto/if_alg.h`. Runtime signals include successful `socket(AF_ALG, ...)` bind/accept/sendmsg/recvmsg flows, correct behavior for keyed and nokey sockets, poll wakeups, AIO completion, and no leaked pinned pages or scatterlists under error exits.
