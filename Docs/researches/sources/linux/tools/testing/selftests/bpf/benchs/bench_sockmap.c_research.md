# Research: sources/linux/tools/testing/selftests/bpf/benchs/bench_sockmap.c

## Purpose
Benchmarks sockmap and sk_msg forwarding modes by moving data through connected TCP socket pairs with optional BPF verdict, parser, and pass-through programs.

## Important APIs/data structures
`enum SOCKMAP_ARG_FLAG` defines RX/TX normal, pass, verdict ingress/egress, strparser, delay, and producer duration options. `ctx` stores skeleton, selected mode, five fds, byte/call counters, file size, consumer delay, run duration, and stream parser size.

## Control flow
Validation requires `-c 2 -p 1 -a`. Setup loads `bench_sockmap_prog`, creates two loopback TCP pairs, then attaches RX stream parser/verdict or TX sk_msg verdict programs and populates sock maps. Producer builds a patterned tmpfile and repeatedly sends it with `sendfile`. Consumers read from the target socket, optionally act as proxy in normal mode, verify byte order, and update counters. Reporting prints send, BPF, and receive MB/s plus call rates.

## Dependencies
Uses sockets, `sendfile`, libbpf `bpf_prog_attach`, sockmap map updates, `bench_sockmap_prog.skel.h`, and `bpf_util.h`.

## Integration points
Exported as `sockmap` with argp-controlled modes. BPF maps `sock_map_rx` and `sock_map_tx` and BSS fields such as `verdict_dir`, `pkt_size`, and `process_byte` are the main skeleton contract.

## Risks
Nonblocking send behavior, socket buffer limits, ENOMEM/ENOBUFS, consumer delays, and stream parser sizing can skew or stall results. The data verifier exits on any mismatch, making correctness failure explicit.

## Test/build signals
A healthy run prints per-iteration send/BPF/receive rates and a final total transfer summary. Setup failures name socket creation, sockmap setup, or attach/update errors.
