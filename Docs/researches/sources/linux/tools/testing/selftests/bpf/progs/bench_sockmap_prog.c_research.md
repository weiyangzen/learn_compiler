# Research: sources/linux/tools/testing/selftests/bpf/progs/bench_sockmap_prog.c

## Purpose
Provides sockmap/sk_msg benchmark programs for parser, verdict, redirect, pass, byte counting, and drop counting.

## Important APIs/Data Structures
Defines globals `process_byte`, `verdict_dir`, `dropped`, and `pkt_size`, maps `sock_map_rx` and `sock_map_tx`, and programs for `sk_skb/stream_parser`, `sk_skb/stream_verdict`, and `sk_msg`.

## Control Flow
The parser returns configured `pkt_size`. The stream verdict program redirects to `sock_map_rx` key 1 using `verdict_dir`, increments `dropped` if redirect returns `SK_DROP`, and atomically adds skb length to `process_byte`. Pass variants only count bytes and return pass. The sk_msg verdict redirects to `sock_map_tx` and counts message size.

## Dependencies
Depends on `linux/bpf.h`, `bpf_helpers.h`, `bpf_endian.h`, sockmap/sk_msg helper support, and benchmark userspace that configures maps and globals.

## Integration Points
Integrates BPF stream parser/verdict and sk_msg verdict paths with sockmap benchmark infrastructure.

## Risks
Map key 1 must be populated by userspace for redirects. `pkt_size` and `verdict_dir` directly alter parser and redirect behavior, so benchmark configuration controls semantics.

## Test/Build Signals
Success is successful load/attach to sockmap hooks and observed `process_byte`/`dropped` counters matching benchmark traffic and redirect outcomes.
