# Research: sources/linux/include/linux/skmsg.h

## Purpose
This header defines socket-message and psock support used by BPF sockmap/sockhash, stream parser, socket redirect, and ingress message queues. It describes how socket data is represented as scatterlists and how BPF programs attach to sockets for parsing, verdict, and redirection.

## Important APIs/Data Structures
Key structures are `struct sk_msg_sg`, `struct sk_msg`, `struct sk_psock_progs`, `struct sk_psock_link`, `struct sk_psock_work_state`, and `struct sk_psock`. The message scatterlist is a circular ring of up to `MAX_MSG_FRAGS` entries plus extra chaining entries, with `start`, `curr`, `end`, `size`, and copy bitmaps. The psock stores attached BPF programs/links, ingress skb/message queues, stream parser state when enabled, saved socket callbacks, protocol restore hooks, delayed work, refcounting, and link management.

Important APIs include message allocation/copy/free/trim/return (`sk_msg_alloc()`, `sk_msg_clone()`, `sk_msg_free*()`, `sk_msg_return*()`), iterator copy/zerocopy receive helpers, psock init/stop/drop/get/put, stream parser setup wrappers, verdict start/stop, `sk_psock_msg_verdict()`, program replacement/drop helpers, ingress queue helpers, and skb redirect metadata helpers (`skb_bpf_set_redir()`, `skb_bpf_redirect_fetch()`, `skb_bpf_redirect_clear()`).

## Control Flow
Messages are initialized with `sk_msg_init()`, populated by memory-copy or zerocopy iterator helpers, and advanced through circular scatterlist indices using `sk_msg_iter_*` helpers. Queueing to a psock locks `ingress_lock`, verifies `SK_PSOCK_TX_ENABLED`, appends to `ingress_msg`, and updates `msg_tot_len`; dequeue and peek paths mirror that locking. BPF program pointers are installed with atomic exchange/compare-exchange helpers that drop old references. Psock lifetime uses RCU lookup from socket user data plus refcount acquisition, and final put calls `sk_psock_drop()`.

## Dependencies
It depends on BPF core types, filter program refs, scatterlists, `sk_buff`, sockets, TCP helpers, stream parser support, list/spinlock/refcount/workqueue infrastructure, RCU socket user data, and slab allocation helpers such as `kzalloc_obj()`. Several functions compile to stubs or are gated by `CONFIG_BPF_STREAM_PARSER` and `CONFIG_NET_SOCK_MSG`.

## Integration Points
Sockmap/sockhash and BPF verdict programs use this header to intercept stream or skb data and redirect it between sockets. TCP/UDP query helpers (`sk_psock_msg_inq()`, `sk_msg_first_len()`) expose queued message lengths. Socket callback replacement/restoration ties psock state into normal socket data-ready, write-space, close, destroy, and unhash flows. `sk_buff._sk_redir` stores redirect target and flags used by BPF skb paths.

## Risks
The scatterlist ring is sensitive to off-by-one and wraparound errors. Queue length updates must stay under `ingress_lock` except for documented `READ_ONCE()` observation. Psock callback restoration and program replacement require correct refcount and RCU ordering to avoid use-after-free. Redirect pointers encode low flag bits, so pointer alignment and `BPF_F_PTR_MASK` must remain valid.

## Test/Build Signals
Build with `CONFIG_NET_SOCK_MSG`, `CONFIG_BPF_STREAM_PARSER`, and BPF sockmap support enabled and disabled. Runtime signals include BPF sockmap selftests, stream parser tests, socket redirect tests, refcount/RCU diagnostics, and correct `SIOCINQ`-style queued byte reporting for psock-backed sockets.
