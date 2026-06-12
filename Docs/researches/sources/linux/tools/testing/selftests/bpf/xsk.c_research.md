# Research: sources/linux/tools/testing/selftests/bpf/xsk.c

## Purpose
This file implements a local AF_XDP userspace access library for BPF selftests. It creates UMEM regions, maps producer/consumer rings, creates shared or unshared XSK sockets, attaches/detaches XDP programs, updates XSK maps, queries XDP attach mode, and changes MTU through netlink.

## Important APIs/data structures
- Internal `struct xsk_umem`, `struct xsk_ctx`, and `struct xsk_socket` track UMEM FD/rings, per-interface queue contexts, refcounts, and socket ring pointers.
- Public functions include `xsk_umem__create/delete`, `xsk_socket__create/create_shared/delete`, `xsk_umem__fd`, `xsk_socket__fd`, `xsk_attach_xdp_program`, `xsk_detach_xdp_program`, `xsk_update_xskmap`, `xsk_clear_xskmap`, `xsk_is_in_mode`, and `xsk_set_mtu`.
- Uses AF_XDP socket options: `XDP_UMEM_REG`, fill/completion/RX/TX ring setup, `XDP_MMAP_OFFSETS`, and shared-UMEM bind flags.
- Uses libbpf map/program APIs and route netlink for MTU changes.

## Control flow
UMEM creation opens an AF_XDP socket, registers the UMEM area, sets up fill/completion rings, and returns ring metadata. Socket creation selects default/user config, reuses or creates per-queue contexts, configures RX/TX rings, mmaps ring pages, binds the socket to interface/queue, and handles shared-UMEM state. Delete paths unmap rings, update context/UMEM refcounts, and close the appropriate file descriptors.

## Dependencies
The file depends on Linux AF_XDP UAPI, mmap-able ring offsets, libbpf, kernel list macros, memory barriers used by inline ring helpers, route netlink, and page-aligned UMEM memory from callers.

## Integration points
It is consumed by AF_XDP/XDP tests such as `xdp_hw_metadata` and `xskxceiver`. It provides the userspace counterpart to XSKMAP BPF redirection and interface XDP program attachment.

## Risks
- Ring mmap/unmap ownership is subtle for shared UMEM and refcounted contexts.
- Error paths must preserve UMEM/socket refcounts or later cleanup can leak FDs/mappings.
- AF_XDP behavior depends on kernel, driver, queue, zerocopy/copy mode, and bind flags.
- `xsk_set_mtu` returns raw netlink errors and requires network-admin privileges.

## Test/build signals
Build signal is successful compilation with libbpf and Linux AF_XDP headers. Runtime signals include successful UMEM registration, socket bind, ring reserve/peek operations in consumers, XSK map updates, and clean deletion without `-EBUSY` when sockets are closed first.
