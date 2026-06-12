# Research: sources/linux/tools/testing/selftests/bpf/progs/test_misc_tcp_hdr_options.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_misc_tcp_hdr_options.c` is a BPF selftest source whose purpose is to serve as a focused BPF selftest program for verifier, helper, or libbpf behavior covered by its harness. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `misc_estab@sockops`; data types `struct bpf_sock_ops`, `struct tcphdr`, `struct ipv6hdr`, `struct tcp_exprm_opt`, `struct tcp_opt`; key macros/constants `BPF_PROG_TEST_TCP_HDR_OPTIONS`. The program contexts covered are socket-ops context.

## Control Flow

Control enters through `misc_estab` attached at `sockops`. The entry points delegate to local helpers such as `__check_active_hdr_in`, `check_active_syn_in`, `check_active_hdr_in`, `active_opt_len`, `write_active_opt`, `handle_hdr_opt_len`, `handle_write_hdr_opt`, `handle_parse_hdr`, and 1 more for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<stddef.h>`, `<errno.h>`, `<stdbool.h>`, `<sys/types.h>`, `<sys/socket.h>`, `<linux/ipv6.h>`, `<linux/tcp.h>`, `<linux/socket.h>`, and 4 more; local selftest headers `test_tcp_hdr_options.h`; BPF helpers `bpf_load_hdr_opt`, `bpf_getsockopt`, `bpf_reserve_hdr_opt`, `bpf_store_hdr_opt`, `bpf_sock_ops_cb_flags_set`, `bpf_setsockopt`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

Packet parsing must keep every header access guarded by `data_end` checks because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `sockops`; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
