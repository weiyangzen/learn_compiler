# Research: sources/libbpf/include/uapi/linux/if_xdp.h

Source group: `group-004752-8a1abef71386`
Grouped report: `Docs/researches/groups/group-004752-8a1abef71386_research.md`

## `sources/libbpf/include/uapi/linux/if_xdp.h`
Purpose: UAPI for AF_XDP sockets and UMEM/ring layout. It defines socket flags, mmap offsets, register/config structs, statistics, descriptor format, and transmit metadata/offload signaling.

Important symbols/configuration: `XDP_SHARED_UMEM`, `XDP_COPY`, `XDP_ZEROCOPY`, `XDP_USE_NEED_WAKEUP`, `XDP_USE_SG`; `struct sockaddr_xdp`; ring layout structs `xdp_ring_offset` and `xdp_mmap_offsets`; socket option numbers `XDP_MMAP_OFFSETS`..`XDP_MAX_TX_SKB_BUDGET`; `struct xdp_umem_reg`, `xdp_statistics`, `xdp_options`, `xsk_tx_metadata`, and `xdp_desc`. Descriptor option bits are `XDP_PKT_CONTD` and `XDP_TX_METADATA`.

Dependencies/integration: depends only on `<linux/types.h>`. It bridges AF_XDP user space, NIC driver behavior, and XDP program execution semantics.

Risks/study notes: ring offsets and descriptor layout are strict ABI; any mismatch breaks shared-memory communication. The comments around `NEED_WAKEUP`, scatter-gather, and offload metadata are operationally important because behavior changes depend on opt-in flags.
