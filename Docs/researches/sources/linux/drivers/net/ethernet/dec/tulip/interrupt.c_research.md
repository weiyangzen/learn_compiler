# Research: sources/linux/drivers/net/ethernet/dec/tulip/interrupt.c

## Purpose

This file implements receive refill, optional NAPI polling, RX packet handling, PHY interrupt handling, and the main interrupt service routine for the multipart Tulip driver.

## Important APIs and Data Structures

The visible functions are `tulip_refill_rx()`, `oom_timer()` and `tulip_poll()` when `CONFIG_TULIP_NAPI` is enabled, and `tulip_interrupt()`. Without NAPI, static `tulip_rx()` handles RX directly in interrupt context. `phy_interrupt()` handles HPPA-style PHY IRQ changes when `HAS_PHY_IRQ` is set.

The code operates on `struct tulip_private`, especially RX/TX rings, skb buffer arrays, `cur_rx`, `dirty_rx`, `cur_tx`, `dirty_tx`, CSR base address, PCI device, NAPI state, timers, chip ID, interrupt masks, CSR6 mode, and mitigation flags.

## Control Flow

`tulip_refill_rx()` walks consumed RX entries from `dirty_rx` to `cur_rx`, allocates skbs when needed, DMA maps them, writes descriptor buffer addresses, and returns descriptor ownership to the chip. It also restarts LC82C168 RX if the chip stopped due to missing buffers.

With NAPI, `tulip_interrupt()` masks RX interrupts and schedules `tulip_poll()` for RX work. `tulip_poll()` acknowledges RX status, scans descriptors until budget or ring exhaustion, validates packet status and length, copies small packets or passes ring skbs up, updates stats, refills the ring, optionally toggles hardware interrupt mitigation, completes NAPI, and reenables RX interrupts. If refill fails, it starts `oom_timer()` and leaves RX interrupts disabled until retry.

Without NAPI, `tulip_interrupt()` acknowledges all current interrupts and calls static `tulip_rx()` directly, then refills RX. TX completion is handled in the common interrupt path by walking dirty TX descriptors, unmapping DMA, updating errors/stats, freeing skbs, and waking the queue. Abnormal interrupt handling adjusts TX threshold/store-and-forward on underflow, restarts RX/TX on stalls, invokes chip-specific link-change callbacks, logs PCI system errors, and can temporarily mask interrupts if too much work is observed.

## Dependencies

The file depends on `tulip.h` for descriptor bits, CSR constants, ring sizes, chip tables, and helpers such as `tulip_restart_rxtx()` and `tulip_start_rxtx()`. It uses PCI DMA APIs, netdevice RX APIs, NAPI APIs under configuration, timers, and MMIO.

## Integration Points

Tulip core installs `tulip_interrupt()` as the device IRQ handler and initializes NAPI/timers/rings. `21142.c` link-change code can be invoked through `tp->link_change`. The Makefile links this file into `tulip.o`.

## Risks

Interrupt masking and acknowledgement are subtle, especially in the NAPI path where comments note races that may cause redundant interrupts but must not lose events. RX OOM handling intentionally leaves RX interrupts disabled and relies on a timer. DMA ownership, descriptor status validation, and queue wake thresholds are critical. Link-change callbacks must not be called under locks that conflict with timer deletion.

## Test and Build Signals

Build signals depend on `CONFIG_TULIP`, optionally `CONFIG_TULIP_NAPI` and `CONFIG_TULIP_NAPI_HW_MITIGATION`. Runtime signals include RX/TX counters, no persistent RX suspend/OOM timer loops, queue wake after TX completion, correct interrupt moderation behavior, link-change callbacks firing, and logged abnormal interrupts only under real error conditions.
