# Research: sources/linux/drivers/net/ethernet/ibm/emac/mal.c

## Purpose

`mal.c` implements the Memory Access Layer subdriver used by IBM 4xx EMAC ports for descriptor-ring DMA and shared NAPI polling. It owns MAL DCR setup, channel allocation, EOB/error interrupts, coherent descriptor memory, and dispatch to registered communication MAC clients.

## Important APIs/Data Structures

- `mal_register_commac()` and `mal_unregister_commac()` claim/release TX/RX channel masks for an EMAC client and enable/disable MAL NAPI when the first/last client is present.
- `mal_set_rcbs()`, `mal_tx_bd_offset()`, and `mal_rx_bd_offset()` define per-channel RX buffer sizing and descriptor-ring layout.
- `mal_enable_*_channel()` and `mal_disable_*_channel()` program MAL channel active/reset registers.
- `mal_poll_add()`, `mal_poll_del()`, `mal_poll_disable()`, and `mal_poll_enable()` manage the subset of COMMACs eligible for NAPI service.
- `mal_poll()` calls each COMMAC's TX and RX callbacks under a shared budget.
- `mal_probe()` maps DCRs, allocates descriptor memory, requests interrupts, programs defaults, and publishes `struct mal_instance`.

## Control Flow

Probe reads device-tree channel counts, maps the DCR range, applies SoC feature flags, initializes lists and a dummy netdev for NAPI, resets and configures MAL, allocates coherent descriptor rings for all channels, programs TX/RX descriptor pointers, requests system/error/EOB IRQs, enables error and EOB interrupts, and stores driver data.

TX/RX EOB IRQ handlers disable further EOB interrupts and schedule NAPI. The poller first reclaims TX for all polled COMMACs, then calls each enabled COMMAC RX poll until the budget is exhausted. When done, it completes NAPI, reenables EOB IRQs, and checks for "rotting" RX work or stopped channels that require rescheduling. Descriptor-error IRQs mark affected COMMACs stopped and call the EMAC `rxde` callback.

## Dependencies

The file depends on platform/OF IRQ APIs, DCR access, DMA coherent allocation, NAPI, local `core.h` and `mal.h`, and optional PPC native DCR paths for interrupt coalescing status clear.

## Integration Points

EMAC clients register `struct mal_commac` callbacks and receive descriptor slices from MAL's shared coherent ring. The MAL platform driver is registered from `core.c` module init before EMAC probing. Ethtool register dumps call `mal_dump_regs()` through the EMAC core.

## Risks

Channel mask conflicts would corrupt descriptor ownership, so registration checks are critical. Poll disabling uses bit-wait semantics and NAPI synchronization, making deadlocks possible if called from the wrong context. Error interrupt handling must coordinate with poller state for stopped RX channels. The checked source contains duplicated local declarations in `mal_serr()` and `mal_probe()`, which are build-risk signals in this snapshot.

## Test/Build Signals

Build should cover MAL v1/v2 and optional common-error/clear-ICINTSTAT features. Runtime signals include MAL probe logs with channel counts, successful EMAC channel registration, EOB interrupts driving NAPI, TX/RX traffic across all configured channels, ethtool MAL register dumps, and correct recovery/logging from descriptor or bus errors.
