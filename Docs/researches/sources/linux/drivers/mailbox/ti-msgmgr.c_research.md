# Research: sources/linux/drivers/mailbox/ti-msgmgr.c

## Purpose
This file implements the Texas Instruments Message Manager and Secure Proxy mailbox controller. It turns SoC-specific queue or thread registers into Linux mailbox channels for TI firmware protocols and inter-processor messaging.

## Important APIs/Data Structures
`struct ti_msgmgr_desc` describes SoC layout: queue count, message size, register names, status masks, valid queues, and whether the instance is Secure Proxy. `struct ti_queue_inst` models one mailbox queue/thread with data, state, control, IRQ, direction, channel, and RX buffer state. `struct ti_msgmgr_inst` holds mapped regions and the mailbox controller. The mailbox operations are `ti_msgmgr_queue_startup()`, `ti_msgmgr_queue_shutdown()`, `ti_msgmgr_queue_peek_data()`, `ti_msgmgr_last_tx_done()`, and `ti_msgmgr_send_data()`.

## Control Flow
`ti_msgmgr_probe()` matches a descriptor, maps the data/status/control regions, allocates queue instances and channels, initializes per-queue register offsets, and registers the controller. `of_xlate` maps phandle cells to a queue for legacy Message Manager or a thread index for Secure Proxy. Startup determines Secure Proxy direction, allocates RX buffers, and requests RX IRQs for receive queues. RX IRQs verify status, read a full message via `readl()`, and deliver `struct ti_msgmgr_message`; TX writes data words and pads/clears remaining registers.

## Dependencies
The file uses platform devices, OF IRQ lookup, named MMIO resources, `linux/mailbox_controller.h`, `linux/soc/ti/ti-msgmgr.h`, `readl_poll_timeout_atomic()`, and PM callbacks.

## Integration Points
Supported compatibles are `ti,k2g-message-manager` and `ti,am654-secure-proxy`. Clients interact through mailbox phandles and pass `struct ti_msgmgr_message` buffers. Suspend switches RX queues to polling so late TI SCI calls can complete during noirq phases.

## Risks
RX/TX register access intentionally uses 32-bit `readl()`/`writel()` rather than bulk I/O, because partial or reordered access can break queue hardware. IRQ ownership is lazy and shared. The local source includes a duplicated `return 0;` and a duplicated error-print argument line in `ti_msgmgr_of_xlate()`, which are build-quality warning signs.

## Test/Build Signals
Compile with K2G or AM654 mailbox support and validate named resources match descriptor names. Runtime signals include successful mailbox registration, IRQ request success for RX queues, nonzero Secure Proxy TX credits, and suspend/resume transitions that disable and re-enable RX IRQs for polled mode.
