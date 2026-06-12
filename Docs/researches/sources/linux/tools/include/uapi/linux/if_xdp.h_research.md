# Research: sources/linux/tools/include/uapi/linux/if_xdp.h

## Purpose

`if_xdp.h` defines the AF_XDP socket userspace ABI for high-performance packet I/O through XDP rings and UMEM. It specifies bind flags, ring offsets, socket options, descriptors, statistics, and TX metadata.

## Important APIs and Data Structures

Key structures are `sockaddr_xdp`, `xdp_ring_offset`, `xdp_mmap_offsets`, `xdp_umem_reg`, `xdp_statistics`, `xdp_options`, `xsk_tx_metadata`, and `xdp_desc`. Important constants include `XDP_SHARED_UMEM`, `XDP_COPY`, `XDP_ZEROCOPY`, `XDP_USE_NEED_WAKEUP`, `XDP_USE_SG`, ring socket options, mmap page offsets, unaligned chunk masks, TX metadata flags, `XDP_PKT_CONTD`, and `XDP_TX_METADATA`.

## Control Flow

Userspace creates an AF_XDP socket, registers UMEM, configures RX/TX/fill/completion rings, mmaps ring offsets, binds with `sockaddr_xdp`, then exchanges descriptors with producer/consumer indices. Optional TX metadata requests timestamp, checksum, or launch-time offload.

## Dependencies

The header includes `<linux/types.h>` for fixed-width UAPI fields.

## Integration Points

It integrates XDP programs, network drivers, zero-copy packet processing, page-pool-backed memory, and netdev feature reporting.

## Risks

Ring memory ordering and wakeup semantics are critical. Multi-buffer packets require `XDP_USE_SG`; otherwise packets may be dropped. TX metadata support depends on driver features and must be matched with `xdp_desc.options`.

## Test and Build Signals

Signals include AF_XDP bind/setup tests, mmap offset validation, copy and zero-copy mode tests, wakeup behavior, scatter-gather packet delivery, and TX metadata completion checks.
