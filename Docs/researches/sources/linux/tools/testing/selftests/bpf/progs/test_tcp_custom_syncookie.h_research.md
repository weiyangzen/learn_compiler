# Research: sources/linux/tools/testing/selftests/bpf/progs/test_tcp_custom_syncookie.h

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_tcp_custom_syncookie.h` implements a custom TCP SYN cookie parser/generator selftest covering TCP option parsing, checksums, MSS tables, timestamps, and syncookie kfunc integration; as a header it centralizes ABI-like declarations for companion BPF programs. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- types `in6_addr`.
- macros/constants `_TEST_TCP_SYNCOOKIE_H`, `__packed`, `__force`, `swap`, `swap_array`, `__get_unaligned_t`, `get_unaligned`.

## Control Flow
No executable `SEC()` BPF entry point appears in this file; it is consumed as a header, static-link object, or verifier fixture rather than as a standalone attach target. Control starts in TC classifier/action sections, parses skb headers through direct access or `bpf_skb_load_bytes`, mutates skb metadata or packet layout, and returns TC action codes. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on BPF helpers or kfunc-style calls `bpf_htonl`, `bpf_ntohl`, `bpf_ntohs`.

## Integration Points
companion C sources include this header so constants, structures, and inline helpers stay ABI-compatible.

## Risks
Tcp tests are sensitive to byte order, option length accounting, checksum handling, and callback op sequencing; tc tunnel and neighbor tests are sensitive to skb headroom, gso flags, network byte order, and redirect environment setup.

## Test and Build Signals
build signal is successful inclusion by companion BPF objects; test signal comes from consumers compiling and using the declared constants, structures, and inline helpers consistently.
