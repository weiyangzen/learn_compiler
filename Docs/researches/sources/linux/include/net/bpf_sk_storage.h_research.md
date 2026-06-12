# Research: sources/linux/include/net/bpf_sk_storage.h

## Purpose

This header declares BPF socket local-storage hooks. It connects socket lifetime, cloning, sock_diag dumping, and BPF helper prototypes for getting/deleting storage associated with `struct sock`.

## Important APIs/data structures

- `bpf_sk_storage_free(struct sock *sk)` is the unconditional socket cleanup hook.
- `bpf_sk_storage_get_proto`, `bpf_sk_storage_delete_proto`, `bpf_sk_storage_get_tracing_proto`, and `bpf_sk_storage_delete_tracing_proto` expose BPF helper prototypes for normal and tracing contexts.
- Under `CONFIG_BPF_SYSCALL`, `bpf_sk_storage_clone()` copies storage from one socket to another, `bpf_sk_storage_diag_alloc()` prepares diagnostic dump filtering/state from netlink attributes, `bpf_sk_storage_diag_free()` releases it, and `bpf_sk_storage_diag_put()` emits storage diagnostics into an skb.
- When `CONFIG_BPF_SYSCALL` is disabled, clone and diag helpers are inline stubs that return success, `NULL`, or no-op behavior.

## Control flow

Socket teardown calls `bpf_sk_storage_free()`. Socket cloning paths call `bpf_sk_storage_clone()` when BPF syscall support exists, otherwise the stub succeeds without copying storage. Diagnostic paths allocate a `bpf_sk_storage_diag`, use it to append storage data to a sock_diag skb with `bpf_sk_storage_diag_put()`, then free it. BPF program execution reaches storage through the exported function prototypes registered elsewhere.

## Dependencies

The header includes RCU/list/hash/type/spinlock/BPF/socket/sock_diag/BTF/local-storage definitions and forward-declares `struct sock`, `struct bpf_local_storage_elem`, `struct bpf_sk_storage_diag`, `struct sk_buff`, and `struct nlattr`. It depends on `CONFIG_BPF_SYSCALL` for real clone/diagnostic declarations.

## Integration points

The socket core uses this header for lifecycle hooks. BPF verifier/helper registration uses the exported `bpf_func_proto` objects. Sock_diag netlink code uses the diagnostic allocation and emission API to include BPF socket storage in dumps.

## Risks

The stubs intentionally make storage operations disappear when BPF syscall support is disabled; callers must not assume diagnostic data exists in that configuration. Socket cloning must preserve correct ownership and lifetime for local storage elements. Diagnostic emission must respect skb capacity and report `res_diag_size` accurately. Cleanup ordering with socket destruction is sensitive because storage may be referenced from BPF maps and RCU-protected structures.

## Test/build signals

Builds should cover `CONFIG_BPF_SYSCALL=y` and disabled configurations. Runtime tests should cover socket storage get/delete helpers, socket clone inheritance, socket teardown cleanup, sock_diag dump filtering and sizing, and tracing helper availability.
