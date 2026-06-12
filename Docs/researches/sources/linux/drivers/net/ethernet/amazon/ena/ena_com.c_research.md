# Research: sources/linux/drivers/net/ethernet/amazon/ena/ena_com.c

## Purpose

This file implements the ENA communication layer. It manages admin submission/completion queues, AENQ setup and dispatch, MMIO-readless register reads, PHC shared-memory timestamp retrieval, device reset/version validation, IO queue creation/destruction, feature negotiation, statistics, RSS programming, host attributes, interrupt moderation, and LLQ device mode configuration.

## Important APIs/Data Structures

- Internal `struct ena_comp_ctx` tracks each admin command completion, wait object, status, opcode, and user completion buffer.
- `ena_com_execute_admin_command()` is the central synchronous admin command API.
- Admin lifecycle APIs include `ena_com_admin_init()`, `ena_com_admin_destroy()`, polling mode toggles, interrupt completion handler, abort, and wait-for-abort.
- Device APIs include `ena_com_validate_version()`, `ena_com_get_dma_width()`, `ena_com_dev_reset()`, `ena_com_get_dev_attr_feat()`, and link/stats/MTU helpers.
- IO queue APIs include `ena_com_create_io_queue()`, `ena_com_destroy_io_queue()`, `ena_com_create_io_cq()`, `ena_com_destroy_io_cq()`, and `ena_com_get_io_handlers()`.
- PHC APIs allocate/configure/destroy shared response memory and retrieve timestamps using a doorbell/request-id protocol.
- RSS APIs allocate resources, set/get hash function and key, set/get hash control, and set/get indirection tables.

## Control Flow

Admin initialization verifies device readiness, allocates completion contexts, admin SQ/CQ, AENQ memory, programs queue base/capability registers, stores the doorbell address, and marks the admin queue running. Admin command submission captures a completion context under `q_lock`, writes the command into the SQ, advances tail and phase, rings the doorbell, then waits either by polling the CQ or sleeping for an interrupt-driven completion. Completion handling validates phase bits, copies CQEs, marks contexts complete, advances heads, and updates stats.

Feature and queue control flow is layered on top of admin commands. IO queue creation initializes SQ/CQ memory, creates CQ with device admin command, creates SQ bound to the CQ index, then stores returned device queue indices and doorbell/LLQ addresses. Device reset writes reset reason, waits for reset-in-progress to assert and clear, then refreshes admin timeout. AENQ handling walks phase-owned events, dispatches by group, advances the head, and rings the AENQ head doorbell.

## Dependencies

The implementation depends on `ena_com.h`, which brings in ENA admin/register/eth IO definitions and Linux DMA, IO, wait, spinlock, netdev, time, and memory APIs. It also relies on BAR register offsets and bit masks from `ena_regs_defs.h`, although that file is outside this work item.

## Integration Points

Netdev-facing ENA code calls these APIs during PCI probe, device restore, queue setup, interrupt handling, ethtool stats/RSS operations, PTP/PHC setup, and teardown. `ena_eth_com.c` uses the initialized IO SQ/CQ state for datapath descriptor operations. `ena_devlink.c` uses PHC support and enablement signals through this communication layer.

## Risks

Admin command correctness depends on queue depth masks, phase toggles, command IDs, memory barriers, and completion timeouts. Timeout paths set `running_state = false`, which can cascade into later `-ENODEV` results. DMA address validation depends on `dma_addr_bits` being initialized before programming address-bearing commands. PHC timestamp retrieval busy-waits until an expire timeout and can enter a blocked state. RSS and LLQ setup rely on feature negotiation; unsupported or mismatched feature masks must be handled carefully.

## Test/Build Signals

Build should cover all exported APIs and ABI structure use. Runtime signals include successful admin init, version validation, DMA width query, `GET_FEATURE` sequence, IO queue create/destroy, admin interrupt and polling modes, reset completion, AENQ dispatch, ENI/SRD/customer stats retrieval, RSS configuration, PHC timestamp requests, interrupt moderation initialization, LLQ fallback/configuration, and leak-free teardown after failures.
