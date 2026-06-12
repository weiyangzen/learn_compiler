# Research: sources/linux/drivers/w1/masters/omap_hdq.c

## Purpose
This file implements a Texas Instruments OMAP HDQ/1-Wire master driver. It supports HDQ mode and 1-Wire mode over the same controller, using interrupts, runtime PM, and W1 master callbacks.

## Important APIs/data structures
`struct hdq_data` stores the device, MMIO base, transaction mutex, saved interrupt status plus spinlock, and mode. Register macros cover revision, TX/RX data, control/status, interrupt status, and control bits. W1 callbacks include `omap_w1_read_byte()`, `omap_w1_write_byte()`, `omap_w1_reset_bus()`, an HDQ-mode custom `omap_w1_search_bus()`, and a 1-Wire-mode `omap_w1_triplet()`. A module parameter `w1_id` controls synthetic HDQ-mode slave id generation.

## Control flow
Probe allocates state, maps registers, initializes locks, reads `ti,mode` to choose HDQ or 1-Wire behavior, enables runtime PM, powers the device, logs hardware revision, requests IRQ, issues a break, autosuspends, fills the static `omap_w1_master` data pointer, and registers with W1. The ISR ORs hardware interrupt status into saved state and wakes waiters.

HDQ write, read, break, and triplet paths serialize with `hdq_mutex`, manipulate control/status bits, wait for TX/RX/TIMEOUT interrupt bits with a timeout, clear consumed saved status under spinlock, and use runtime PM around public W1 callbacks. HDQ-mode search does not perform a bus ROM search; it synthesizes a single id from `w1_id` or `0x1` and a calculated CRC.

## Dependencies
The driver depends on platform resources, device tree compatibles `"ti,omap3-1w"` and `"ti,am4372-hdq"`, IRQ handling, wait queues, runtime PM, OF property reading, MMIO access, and W1 core helpers including CRC.

## Integration points
Kconfig `HDQ_MASTER_OMAP` selects this object. The W1 core calls the registered master operations. Device tree `ti,mode` selects HDQ-style synthetic search or 1-Wire triplet search support.

## Risks
`omap_w1_master` is a static shared object; multiple controller instances would share callback fields and data, which is risky unless only one instance exists. Runtime PM failures are collapsed into W1 callback return values. Interrupt status must be cleared in the right order or later operations can see stale bits. HDQ mode's synthetic search only reports one computed id.

## Test/build signals
Build with `CONFIG_HDQ_MASTER_OMAP`. Runtime signals include successful resource mapping, IRQ request, revision log, runtime PM transitions, W1 master registration, reset/break detecting presence, byte read/write completion, and correct search behavior for both HDQ and 1-Wire mode configurations.
