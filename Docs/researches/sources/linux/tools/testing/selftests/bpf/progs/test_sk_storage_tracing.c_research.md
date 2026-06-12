# Research: sources/linux/tools/testing/selftests/bpf/progs/test_sk_storage_tracing.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_sk_storage_tracing.c` is a BPF selftest source whose purpose is to exercise sockmap, sockhash, socket lookup, or socket storage BPF program behavior. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `BPF_PROG@tp_btf/inet_sock_set_state`, `BPF_PROG@fentry/inet_csk_listen_start`, `BPF_PROG@fentry/tcp_connect`, `BPF_PROG@fexit/inet_csk_accept`, `BPF_PROG@tp_btf/tcp_retransmit_synack`, `BPF_PROG@tp_btf/tcp_bad_csum`; maps `sk_stg_map` (BPF_MAP_TYPE_SK_STORAGE; key int; value struct sk_stg); `del_sk_stg_map` (BPF_MAP_TYPE_SK_STORAGE; key int; value int); data types `struct sk_stg`, `struct sock`, `struct task_struct`, `struct proto_accept_arg`, `struct request_sock`, `struct sk_buff`. The program contexts covered are BTF tracepoint context, fentry trampoline context, traffic-control classifier/action context, fexit trampoline context.

## Control Flow

Control enters through `BPF_PROG` attached at `tp_btf/inet_sock_set_state`; `BPF_PROG` attached at `fentry/inet_csk_listen_start`; `BPF_PROG` attached at `fentry/tcp_connect`; `BPF_PROG` attached at `fexit/inet_csk_accept`; `BPF_PROG` attached at `tp_btf/tcp_retransmit_synack`; `BPF_PROG` attached at `tp_btf/tcp_bad_csum`. The entry points delegate to local helpers such as `set_task_info` for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<vmlinux.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_core_read.h>`, `<bpf/bpf_helpers.h>`; BPF helpers `bpf_sk_storage_get`, `bpf_sk_storage_delete`, `bpf_get_current_pid_tgid`, `bpf_get_current_task`, `bpf_core_read_str`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `sk_stg_map`, `del_sk_stg_map`.

## Risks

Socket map state, redirect return codes, and hook type compatibility are sensitive to harness setup. Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `tp_btf/inet_sock_set_state`, `fentry/inet_csk_listen_start`, `fentry/tcp_connect`, `fexit/inet_csk_accept`, `tp_btf/tcp_retransmit_synack`, `tp_btf/tcp_bad_csum`; map creation with the declared types and sizes; CO-RE/BTF relocations resolving to the expected booleans, sizes, or field offsets; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
