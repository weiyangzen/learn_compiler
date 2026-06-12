# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sockmap_basic.c

## Purpose
This broad selftest validates core sockmap and sockhash behavior: map create/update/free, sk_msg and sk_skb attach semantics, BPF link behavior, iterator copying, query APIs, verdict effects on reads, AF_UNIX/AF_VSOCK edge cases, socket replacement/deletion, zero-copy receive, copied sequence recovery, and mixed native/BPF channels.

## Important APIs/data structures
The file uses many generated skeletons: `test_skmsg_load_helpers`, `test_sockmap_update`, `test_sockmap_invalid_update`, `test_sockmap_skb_verdict_attach`, `test_sockmap_progs_query`, pass/drop/change-tail programs, and `bpf_iter_sockmap`. Helpers from `sockmap_helpers.h` and `socket_helpers.h` create socket pairs, checked BPF operations, and timeouts. `connected_socket_v4()` uses TCP repair to manufacture a connected TCP socket without a peer.

## Control flow
`test_sockmap_basic()` dispatches many subtests. Early tests create maps, insert sockets, validate vsock close deletion, attach/detach sk_msg programs, exercise BPF links and link updates, and run a BPF program that copies sockets between maps. Iterator tests populate sockmap/sockhash and compare socket cookies. Verdict tests cover attach conflicts, `bpf_prog_query()`, shutdown notification, `FIONREAD`, `MSG_PEEK`, `bpf_skb_change_tail`, and pass/drop behavior. Later tests cover unconnected Unix sockets, one socket in many entries/maps, same-socket replacement, vsock polling/unconnected rejection, TCP zero-copy receive regression, copied sequence recovery after removing sockets from sockmap, and multi-channel native plus BPF redirected data.

## Dependencies
Dependencies include sockmap/sockhash kernel support, TCP repair, epoll, ioctl `FIONREAD`, TCP zero-copy receive UAPI, AF_UNIX, AF_INET, AF_VSOCK, libbpf link update/query APIs, BPF iterators, and the companion BPF skeletons.

## Integration points
The file is a central integration point for sockmap tests. It combines BPF map operations, program attachment types (`BPF_SK_MSG_VERDICT`, `BPF_SK_SKB_STREAM_VERDICT`, `BPF_SK_SKB_STREAM_PARSER`, `BPF_SK_SKB_VERDICT`), BPF links, iterator link info, and real socket data paths.

## Risks
This suite is sensitive to protocol-specific queue accounting, copied sequence handling, socket type restrictions, and kernel feature availability. Some tests intentionally expect failures, such as unsafe map update load, duplicate attach, unconnected stream insertion, or map update after closing a TCP socket. AF_VSOCK availability may vary by environment.

## Test/build signals
Passing is a collection of subtest signals: successful map updates and cookie comparisons, expected attach/query counts, expected `FIONREAD` values for pass/drop and TCP/UDP, correct `MSG_PEEK` accounting, successful link update constraints, expected map update failures for invalid sockets, and successful data integrity after sockmap removal or mixed native/BPF delivery.
