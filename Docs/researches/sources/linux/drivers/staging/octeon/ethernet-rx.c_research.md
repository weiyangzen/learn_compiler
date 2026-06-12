# Research: sources/linux/drivers/staging/octeon/ethernet-rx.c

## Purpose
Implements NAPI receive processing for Octeon POW work queues and delivers received packets to Linux netdevs.

## Important APIs/Data Structures
`oct_rx_group[16]` stores one IRQ, POW group id, and NAPI instance per receive group. `cvm_oct_rx_initialize()`, `cvm_oct_rx_shutdown()`, and optional `cvm_oct_poll_controller()` are public RX entry points. RX consumes `struct cvmx_wqe` and `union cvmx_buf_ptr`.

## Control Flow
Initialization finds a netdev for NAPI ownership, creates NAPI contexts for configured POW groups, requests work-queue IRQs, programs interrupt thresholds, and schedules initial polling. The interrupt handler disables the IRQ and schedules NAPI. `cvm_oct_poll()` masks the CPU to one POW group, pulls work entries, validates/repairs receive errors, either reuses a hardware-backed skb or copies packet segments into a new skb, sets protocol/checksum metadata, delivers via `netif_receive_skb()`, and updates FPA refill counters. Shutdown disables interrupts, frees IRQs, and deletes NAPI objects.

## Dependencies
Depends on Octeon POW/SSO/FPA/IPD helpers, netdev/NAPI, skb APIs, optional netpoll, and shared device array `cvm_oct_device`.

## Integration Points
Called from `ethernet.c` probe/remove. RX refill interacts with `ethernet-rx.h` and `ethernet-mem.c`. RGMII preamble workaround affects receive-error recovery here.

## Risks
Hardware buffer ownership is complex: zero-copy skb reuse, copied multi-buffer packets, and WQE freeing take different paths. Invalid port ids or down devices drop packets. `panic()` is used for missing netdevs or IRQ allocation failures.

## Test/Build Signals
NAPI should activate for all `pow_receive_groups`, IRQs should re-enable after budget drains, RX counters should advance, checksum offload should be marked only for clean TCP/UDP packets, and FPA refill should prevent packet pool starvation.
