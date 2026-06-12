# Research: sources/linux/drivers/media/pci/cx18/cx18-irq.c

## Purpose
This file implements the PCI interrupt handler for CX23418 software and hardware interrupt sources. It acknowledges status bits, dispatches incoming firmware mailbox commands, and wakes waiters for outgoing mailbox acknowledgments.

## Important APIs/Data Structures
The public entry point is `cx18_irq_handler()`. Static helpers are `xpu_ack()` for SW2 ack wakeups and `epu_cmd()` for SW1 mailbox command dispatch. It uses interrupt status/mask fields in `struct cx18` and mailbox functions from `cx18-mailbox.c`.

## Control Flow
The handler reads SW1, SW2, and HW2 status registers and masks them with cached enable masks. It acknowledges any active bits using write-expect helpers. SW1 command processing is deliberately done before SW2 ack wakeups because firmware times out incoming mailboxes quickly. HW2 I2C interrupt handling is left as a TODO after clearing status. The handler returns `IRQ_HANDLED` only if any masked source was active.

## Dependencies
It depends on `cx18-driver.h`, `cx18-io.h`, `cx18-irq.h`, `cx18-mailbox.h`, and `cx18-scb.h`.

## Integration Points
Probe registers this handler with `request_irq()`. Firmware init enables SW1/SW2 sources. Mailbox API waits on `mb_cpu_waitq` and `mb_apu_waitq`, which this handler wakes for SW2 ack bits. Incoming DMA/debug mailboxes are handed to `cx18_api_epu_cmd_irq()`.

## Risks
Ordering matters: delaying SW1 handling can let firmware self-ack and mark mailboxes stale. Cached masks must match hardware. Shared IRQ use requires returning `IRQ_NONE` when no cx18 bits are active.

## Test/Build Signals
Build validates IRQ handler signature and register constants. Runtime signals include mailbox commands completing, DMA data arrival, no interrupt storms, and high-volume IRQ logs showing expected SW1/SW2 bits.
