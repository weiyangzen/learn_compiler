# Research: sources/linux/drivers/net/wireless/st/cw1200/bh.c

## Purpose
This file implements the CW1200 bottom-half service loop. It serializes device RX/TX work, handles IRQ-driven wakeups, manages firmware buffer accounting, and controls device sleep/wake transitions.

## Important APIs/data structures
Public entry points are `cw1200_register_bh`, `cw1200_unregister_bh`, `cw1200_irq_handler`, `cw1200_bh_wakeup`, `cw1200_bh_suspend`, `cw1200_bh_resume`, `cw1200_enable_powersave`, and `wsm_release_tx_buffer`. The implementation uses `struct cw1200_common` fields such as `bh_rx`, `bh_tx`, `bh_term`, `bh_suspend`, `hw_bufs_used`, `device_can_sleep`, `powersave_enabled`, `wsm_rx_seq`, and `wsm_tx_seq`.

## Control flow
Registration creates a high-priority workqueue and queues `cw1200_bh_work`. IRQs disable device IRQ signaling and increment `bh_rx`; TX producers increment `bh_tx`. The main loop waits for RX, TX, termination, suspend, timeout, or error. RX reads the control register, fetches queued WSM frames, handles piggyback control, releases TX buffers on confirmations, and dispatches to `wsm_handle_rx`. TX wakes the device if needed, asks WSM for the next frame, stamps the TX sequence, writes the frame, and records completion through `wsm_txed`.

## Dependencies
It depends on hardware register I/O from `hwio.c`, bus locking from `hwbus.h`, WSM framing/dispatch routines, firmware clock selection through `cw1200_dpll_from_clk`, debug counters, and TX queue timestamp helpers.

## Integration points
Bus IRQ handlers call `cw1200_irq_handler`. WSM/TX code calls `cw1200_bh_wakeup` and `wsm_release_tx_buffer`. PM code calls suspend/resume helpers. Core probe registers the BH before firmware loading.

## Risks
The loop is concurrency-sensitive: IRQ enable/disable must be under bus lock, sequence numbers must stay synchronized, and `hw_bufs_used` must not underflow. Timeout paths infer missed interrupts or stuck TX confirmations. Device sleep is suppressed after recent scans and while hardware buffers are in use.

## Test/build signals
Build signals are successful linkage with WSM, HWIO, and bus modules. Runtime signals include startup indication delivery, RX/TX progress, no stuck `hw_bufs_used`, suspend/resume completion within one second, and no fatal BH error logs.
