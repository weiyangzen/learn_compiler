# Research: sources/linux/tools/testing/selftests/bpf/xsk.h

## Purpose
This header exposes the AF_XDP helper API and inline ring operations used by BPF selftests. It mirrors a subset of libxdp/libbpf XSK interfaces so tests can manage UMEM, rings, and sockets directly.

## Important APIs/data structures
- `DEFINE_XSK_RING` defines producer and consumer ring structures with cached producer/consumer indices, mask, size, flags, and ring pointer.
- Inline helpers include fill/completion address accessors, TX/RX descriptor accessors, reserve/submit/cancel/peek/release operations, wakeup checks, and UMEM address/offset helpers.
- Config structs `xsk_umem_config` and `xsk_socket_config` define ring sizes, frame geometry, flags, TX metadata length, and bind flags.
- Declares lifecycle and integration functions implemented in `xsk.c`.

## Control flow
Inline producer helpers reserve entries by checking free space, advancing cached producer state, and publishing with store-release barriers. Consumer helpers peek available entries, advance cached consumer state, and release entries with store-release barriers. UMEM helpers convert encoded AF_XDP addresses into base addresses and offsets.

## Dependencies
It depends on Linux `if_xdp.h`, `xdp_desc`, BPF/libbpf declarations, and architecture barrier primitives included by implementation users.

## Integration points
This header is included by AF_XDP tests and utilities that need direct ring access. The declared functions integrate sockets with XDP programs and XSK maps.

## Risks
- Ring helpers rely on memory-ordering semantics; changing barriers or cached-index rules can corrupt producer/consumer synchronization.
- Ring sizes are assumed to be powers of two for mask arithmetic.
- Header-level inline behavior must stay compatible with kernel AF_XDP ring layout.

## Test/build signals
Build signal is successful inclusion by AF_XDP tests. Runtime signal is stable packet movement through fill/RX/TX/completion rings, including correct wakeup behavior and no descriptor reuse corruption.
