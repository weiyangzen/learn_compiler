# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/bpf_iter_setsockopt_unix.c

## Purpose

This file tests BPF iterator-side `bpf_getsockopt` and `bpf_setsockopt` behavior for UNIX stream sockets. It targets socket send-buffer updates discovered through an abstract UNIX socket path.

## Important APIs/data structures

- Skeleton: `bpf_iter_setsockopt_unix`.
- UNIX socket APIs: `socket(AF_UNIX, SOCK_STREAM)`, `bind()`, `getsockname()`, `setsockopt(SO_SNDBUF)`, and `getsockopt(SO_SNDBUF)`.
- Iterator APIs: `bpf_program__attach_iter()` and `bpf_iter_create()`.
- `NR_CASES` defines the number of send-buffer cases compared between BPF-captured values and userspace expectations.

## Control flow

`test_bpf_iter_setsockopt_unix()` opens and loads the skeleton, creates a UNIX socket bound to an anonymous abstract address, copies the resolved `sun_path` into BPF `.bss`, attaches the `change_sndbuf` iterator, creates an iterator fd, and reads it until completion while tolerating `EAGAIN`. It then calls `test_sndbuf()`, which walks each configured case, confirms the BPF-side getsockopt result was set, applies the corresponding userspace `setsockopt(SO_SNDBUF)`, reads back the kernel-adjusted value with `getsockopt()`, and compares it with the value recorded by BPF.

## Dependencies

The test depends on `test_progs.h`, UNIX-domain socket support, and the generated `bpf_iter_setsockopt_unix.skel.h`. It assumes the BPF program can identify the socket by the abstract address copied into `.bss`.

## Integration points

The exported entrypoint is `test_bpf_iter_setsockopt_unix()`. Userspace provides the socket address to the BPF iterator and then validates BPF-side `.data` and `.bss` arrays against normal socket API behavior.

## Risks

`create_unix_socket()` returns `-1` on errors without closing a socket already created before a later bind or getsockname failure. The main test destroys the skeleton but does not close `unix_fd`, so repeated failures or long-running harnesses could leak one fd. The test also relies on abstract UNIX socket path copying matching the BPF program's lookup criteria.

## Test/build signals

Build success requires the UNIX setsockopt iterator skeleton. Runtime success is signaled by successful socket creation, iterator attachment and read completion, and all `NR_CASES` send-buffer values matching the expected userspace `getsockopt()` results.
