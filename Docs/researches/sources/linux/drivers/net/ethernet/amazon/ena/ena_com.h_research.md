# Research: sources/linux/drivers/net/ethernet/amazon/ena/ena_com.h

## Purpose

This header defines the ENA communication-layer public API and state. It bridges the netdev-facing driver with device admin queues, asynchronous events, IO queues, MMIO-readless register access, PHC, RSS, host attributes, interrupt moderation, LLQ configuration, and datapath queue handles.

## Important APIs/Data Structures

- Queue state includes `struct ena_com_io_sq`, `struct ena_com_io_cq`, `struct ena_com_admin_queue`, `struct ena_com_admin_sq`, `struct ena_com_admin_cq`, and `struct ena_com_aenq`.
- Device state is centralized in `struct ena_com_dev`, which owns admin/AENQ state, IO queues, BAR pointers, DMA device, netdev pointer, feature/capability masks, RSS state, PHC state, host attributes, customer metrics, and moderation settings.
- Feature state includes `struct ena_rss`, `struct ena_customer_metrics`, `struct ena_host_attribute`, `struct ena_com_phc_info`, and `struct ena_com_llq_info`.
- Public functions cover MMIO-readless setup, admin init/destroy, reset/version validation, IO queue create/destroy/lookup, admin command execution, AENQ enable/config/handler, PHC init/config/destroy/timestamp, feature queries, stats retrieval, RSS programming, host attributes, interrupt moderation, and device mode selection.
- Inline helpers convert IO queue pointers back to `ena_com_dev`, update interrupt registers, query capability bits, manage adaptive moderation flags, count customer metrics, and rotate LLQ bounce buffers.

## Control Flow

The header establishes the expected lifecycle: initialize MMIO read support, validate/reset device as needed, initialize admin/AENQ queues, query features and DMA width, configure host attributes/RSS/LLQ/PHC/moderation, create IO queues, use datapath helpers, handle admin/AENQ interrupts, and destroy resources during teardown.

## Dependencies

It includes Linux DMA, IO, prefetch, wait, spinlock, netdevice, and type headers. It depends on ENA ABI headers `ena_common_defs.h`, `ena_admin_defs.h`, `ena_eth_io_defs.h`, and `ena_regs_defs.h`.

## Integration Points

`ena_com.c` implements most declared APIs. `ena_eth_com.c` consumes the IO queue structures and inline helpers for TX/RX descriptor preparation. `ena_debugfs.c` reads PHC stats through `ena_com_dev`. `ena_devlink.c` calls PHC support/configuration helpers through the adapter's `ena_dev`.

## Risks

This header exposes many mutable structures to multiple driver components, so invariants such as queue depth being a power of two, phase-bit ownership, DMA address width, and lock ownership must be preserved by callers. Inline `container_of()` helpers depend on `qid` being valid and matching the array slot that contains the queue object.

## Test/Build Signals

Compilation should validate prototypes against implementation files and consumers. Runtime signals include stable admin queue command completion, IO queue creation, TX/RX descriptor handling, PHC timestamp reads, RSS table programming, AENQ event processing, and clean resource destruction.
