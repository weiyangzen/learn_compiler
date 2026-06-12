# Research: sources/linux/arch/sparc/kernel/ldc.c

## Purpose
This file implements the Sun4V Logical Domain Channel link layer. It manages channel allocation, queue registration with the hypervisor, handshake/state transitions, packet TX/RX in raw/reliable/stream modes, and exportable DMA-cookie mapping helpers for guest-to-guest or guest-to-service-domain data transfer.

## Important APIs and Data Structures
- Core structures: `struct ldc_channel`, `struct ldc_packet`, `struct ldc_iommu`, and `struct ldc_version`.
- Lifecycle APIs: `ldc_alloc()`, `ldc_bind()`, `ldc_connect()`, `ldc_disconnect()`, `ldc_unbind()`, `ldc_free()`.
- Data APIs: `ldc_write()`, `ldc_read()`, `ldc_copy()`, `ldc_map_sg()`, `ldc_map_single()`, `ldc_unmap()`, `ldc_alloc_exp_dring()`, `ldc_free_exp_dring()`.
- IRQ handlers: `ldc_rx()` and `ldc_tx()`.
- State helpers: `ldc_state()`, `ldc_set_state()`, `ldc_rx_reset()`, `__ldc_print()`.

## Control Flow
Initialization begins in `ldc_init()`, which reads the machine description, checks `domaining-enabled`, and registers the LDOM hypervisor API group. `ldc_alloc()` validates configuration, selects mode ops (`raw_ops`, `nonraw_ops`, or `stream_ops`), allocates an IOMMU map table, TX/RX queues, optional stream reassembly buffer, and installs IRQ handlers.

`ldc_bind()` registers queues with the hypervisor and moves the channel to `LDC_STATE_BOUND`. For non-raw modes, `ldc_connect()` starts a version/RTS/RTR/RDX handshake. Incoming control frames are processed in `ldc_rx()` through `process_version()`, `process_rts()`, `process_rtr()`, and `process_rdx()`, which drive `hs_state`, sequence numbers, and user-visible link-up events. After handshake completion, reads and writes use mode-specific handlers. Reliable/stream modes fragment messages across 64-byte packets, track `snd_nxt`/`rcv_nxt`, generate ACK/NACK frames, and reset on sequence mismatches.

The IOMMU side builds hypervisor-visible cookies from kernel buffers. `ldc_map_sg()` and `ldc_map_single()` allocate page-table entries, fill cookies, and encode permissions; `ldc_unmap()` and `ldc_copy()` revoke or use those mappings through sun4v hypercalls.

## Dependencies
- Sun4V hypervisor services such as `sun4v_ldc_tx_qconf`, `sun4v_ldc_rx_get_state`, `sun4v_ldc_set_map_table`, `sun4v_ldc_copy`, and `sun4v_ldc_revoke`.
- IOMMU helpers from `<asm/iommu.h>` and `<asm/iommu-common.h>`.
- Machine-description access via `mdesc_grab()`, `mdesc_node_by_name()`, and `mdesc_get_property()`.
- Generic IRQ, scatterlist, bitmap, and allocator support.

## Integration Points
- Exported symbols make this a reusable subsystem for SPARC domain-aware drivers.
- Uses machine-description state from `mdesc.c` to decide whether logical domaining is enabled.
- Depends on caller-supplied event callbacks in `struct ldc_channel_config` for reset, up, and data-ready notifications.

## Risks
- Concurrency is nontrivial: channel state is lock-protected, but the file contains an explicit comment that channel-list management lacks proper serialization.
- Hypervisor operations can fail transiently (`HV_EWOULDBLOCK`) or permanently; many paths recover by forcing channel reset.
- Reliable-mode sequence logic and fragmentation are easy places for silent data corruption if state bookkeeping drifts.
- IRQ registration and queue registration flags must stay consistent across bind/unbind/disconnect failure paths.

## Test/Build Signals
- `core_initcall(ldc_init)` brings the subsystem up early on Sun4V systems.
- The many `EXPORT_SYMBOL()` calls indicate this file is intended as a shared kernel service rather than a leaf driver.
- Build viability depends on Sun4V hypervisor and machine-description support being present in the configuration and platform.
