# Research: sources/linux/net/core/Makefile

## Purpose

This Kbuild file selects the Linux networking core objects that are linked into `net/core/`. It defines the always-built core object set and the optional objects gated by networking, BPF, cgroup, tracing, page-pool, devmem, and diagnostic configuration symbols.

## Important APIs/Data Structures

The file is declarative Kbuild metadata rather than C code. Its important interface is the set of `obj-y` and `obj-$(CONFIG_...)` assignments consumed by the kernel build system.

Key build groups:

- `obj-y` starts with core socket and packet-buffer infrastructure: `sock.o`, `skbuff.o`, `datagram.o`, `stream.o`, `scm.o`, statistics, namespaces, sequence generation, and flow dissection.
- A second `obj-y` block pulls in device, routing/event, filter, reuseport, XDP, GRO/GSO, rtnetlink, and netdev generic-netlink support.
- Feature-specific entries include `CONFIG_PAGE_POOL`, `CONFIG_PROC_FS`, `CONFIG_NET_PKTGEN`, `CONFIG_NETPOLL`, `CONFIG_TRACEPOINTS`, `CONFIG_NET_DROP_MONITOR`, `CONFIG_LWTUNNEL`, `CONFIG_LWTUNNEL_BPF`, `CONFIG_BPF_SYSCALL`, `CONFIG_NET_DEVMEM`, `CONFIG_DEBUG_NET`, and fault-injection support.

## Control Flow

There is no runtime control flow. At build time, Kbuild expands the assignments according to the active kernel configuration:

1. Always include the baseline networking core implementation.
2. Add optional object files when their `CONFIG_*` symbol evaluates to `y` or `m` according to standard Kbuild behavior.
3. Link the selected objects into the networking core built-in or module context chosen by the surrounding kernel build.

## Dependencies

The file depends on the kernel Kbuild object syntax and on configuration symbols defined elsewhere. Within the listed files, it directly controls whether `datagram.o` is always built and whether `bpf_sk_storage.o` is included under `CONFIG_BPF_SYSCALL`.

## Integration Points

- `datagram.o` is part of the unconditional networking core, so generic datagram helpers are expected to be present whenever this directory is built.
- `bpf_sk_storage.o` is included only when `CONFIG_BPF_SYSCALL` is enabled, integrating socket local-storage map support with the BPF syscall/map subsystem.
- Neighboring feature objects such as `sock_map.o`, `skmsg.o`, `lwt_bpf.o`, `page_pool.o`, and `devmem.o` indicate that `net/core/` is the integration point for cross-cutting packet, socket, and offload functionality.

## Risks

- Moving an object between unconditional and conditional lists can silently break link availability for exported symbols or built-in callers.
- Adding a new optional object under the wrong `CONFIG_*` symbol can produce unresolved references in minimal configurations.
- The BPF entries are split across `CONFIG_NET_SOCK_MSG` and `CONFIG_BPF_SYSCALL`; changes need to preserve the intended dependency boundary between socket messaging and BPF map/syscall support.
- Because `datagram.o` is always built, any new dependencies added to `datagram.c` must remain available in baseline networking configurations or be guarded in C code.

## Test/Build Signals

- A successful kernel build with baseline networking enabled validates the unconditional `obj-y` list, including `datagram.o`.
- A build with `CONFIG_BPF_SYSCALL=y` validates inclusion of `bpf_sk_storage.o` and `sock_map.o`.
- Focused configuration coverage should include toggling optional symbols such as `CONFIG_PAGE_POOL`, `CONFIG_NET_DEVMEM`, `CONFIG_TRACEPOINTS`, `CONFIG_LWTUNNEL_BPF`, and `CONFIG_DEBUG_NET` to detect missing guards or dependency drift.
