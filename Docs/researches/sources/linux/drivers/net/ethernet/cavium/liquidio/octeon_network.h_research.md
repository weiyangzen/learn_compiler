# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/octeon_network.h

## Purpose

This header defines the LiquidIO Linux netdev-facing private data, buffer allocation helpers, queue state helpers, and networking integration declarations.

## Important APIs/Data Structures

- `struct lio` is the per-netdev private structure containing interface state, queue indexes, gather-list pools, Octeon device pointer, link information, MTU/capabilities, PTP state, work items, and stats work.
- `struct octnic_gather` tracks DMA-backed scatter/gather descriptors used for Tx fragments.
- Response structures such as `liquidio_if_cfg_resp`, `oct_nic_stats_resp`, `oct_nic_vf_stats_resp`, and `oct_nic_seapi_resp` model firmware replies.
- Inline helpers allocate, recycle, reuse, destroy, map, and unmap receive buffers and SKBs.
- Interface state helpers `ifstate_check()`, `ifstate_set()`, and `ifstate_reset()` wrap `lio->ifstate` bit operations.

## Control Flow

- Receive queue setup uses `recv_buffer_alloc()` to allocate an SKB plus backing page, DMA-map the page, and stash page/DMA metadata in `skb->cb`.
- Fast receive allocation uses linear SKBs via `recv_buffer_fast_alloc()` when page-backed reuse is not needed.
- Recycle/reuse paths flip between two halves of a page, validate page refcount and NUMA locality, and create a fresh small SKB that points to the reusable page metadata.
- Tx queue helpers stop, start, or wake all subqueues based on link and IQ state, updating restart statistics on wake.
- Shutdown can call `wait_for_pending_requests()` to poll the ordered soft-command response list until pending commands drain or a bounded retry expires.

## Dependencies

- Uses Linux networking APIs for SKBs, netdev queues, NAPI-adjacent behavior, DMA mapping, PTP, pages, and atomics.
- Depends on LiquidIO `octeon_device`, DROQ, IQ, common command/response, and gather-list structures.
- Firmware command declarations integrate with NIC control and ethtool code.

## Integration Points

- `lio` is obtained with `GET_LIO(netdev)` and is the central bridge from Linux netdev operations to Octeon queues and firmware state.
- Receive buffer helpers are consumed by DROQ setup and refill paths.
- Queue state helpers are used by open/close/link-change and Tx backpressure paths.
- PTP fields and work queues integrate timestamping and periodic time synchronization with firmware.

## Risks

- `skb->cb` is reused for `octeon_skb_page_info`; other users must not overwrite it while buffers are owned by this driver.
- Page recycling depends on `page_count(page) == 1` and current NUMA node; unexpected references or migration reduce reuse and can cause allocation pressure.
- `ifstate_set()` and `ifstate_reset()` use `atomic_set()` around read/modify/write patterns, not atomic bit operations; concurrent state changes can be lost.
- DMA mappings must be paired carefully: page-backed SKBs use `dma_unmap_page()`, while fast SKBs have no page mapping.

## Test/Build Signals

- Build signal: this header must compile with Linux netdev, PTP, DMA, and LiquidIO queue definitions in scope.
- Runtime signal: stable RX refill, no DMA mapping errors, and Tx subqueues waking after IQ completions show healthy integration.
- Failure signal: RX OOM work scheduling, `pg_info->page NULL`, DMA mapping failures, or stuck stopped subqueues indicate buffer lifecycle or queue accounting issues.
