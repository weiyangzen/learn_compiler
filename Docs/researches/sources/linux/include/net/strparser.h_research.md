# Research: sources/linux/include/net/strparser.h

## Purpose
Defines the stream parser API that frames messages from a byte-stream socket for consumers such as TLS or BPF stream parsing.

## Important APIs/data structures
Key structures are `struct strp_stats`, `struct strp_aggr_stats`, `struct strp_callbacks`, `struct strp_msg`, `struct _strp_msg`, `struct sk_skb_cb`, and `struct strparser`. Important helpers and APIs are `strp_msg()`, `strp_pause()`, `strp_unpause()`, `save_strp_stats()`, `aggregate_strp_stats()`, `strp_init()`, `strp_process()`, `strp_data_ready()`, `strp_check_rcv()`, `strp_stop()`, and `strp_done()`.

## Control flow
A user initializes `struct strparser` with a lower socket and callbacks. Receive readiness calls `strp_data_ready()` or `strp_check_rcv()`, which drive parsing through `parse_msg()` and pass full messages to `rcv_msg()`. `read_sock()` and `read_sock_done()` let the parser pull bytes from the socket. Pause, stop, abort, timer, and work fields coordinate backpressure and asynchronous progress.

## Dependencies
Includes `linux/skbuff.h` and `net/sock.h`. It depends on skb control-buffer layout, socket locking, delayed work, workqueues, and callback implementations supplied by the user.

## Integration points
The `sk_skb_cb` layout embeds parser metadata in `skb->cb[]` alongside TLS and BPF temporary state. TCP BPF stream parser hooks and upper-layer protocols consume this contract to transform raw stream bytes into message skbs.

## Risks
`skb->cb[]` space is shared and size-sensitive. Callback locking is explicit: callbacks are called with the attached socket lock held unless documented otherwise. Incorrect `full_len` parsing, pause/unpause races, or failure to aggregate stats during detach can lose messages or leak parser state.

## Test/build signals
Build signals come from TLS/BPF stream parser configurations. Runtime signals include message framing correctness, pause/unpause behavior, timeout and abort statistics, BPF stream parser selftests, and teardown without workqueue or timer leaks.
