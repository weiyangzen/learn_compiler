# Research: sources/linux/drivers/mailbox/bcm2835-mailbox.c

## Purpose
This driver implements the Raspberry Pi BCM2835 mailbox channel used to communicate between the ARM CPU and the VideoCore firmware. It provides a single mailbox channel using mailbox 1 for writes and mailbox 0 for replies.

## Important APIs/Data Structures
- `struct bcm2835_mbox` stores the register base, spinlock, and mailbox controller.
- `bcm2835_mbox_chan_ops` implements send, startup, shutdown, and polling `last_tx_done`.
- `MAIL0_*` and `MAIL1_*` registers define receive, send, status, and configuration offsets.
- `ARM_MS_FULL`, `ARM_MS_EMPTY`, and `ARM_MC_IHAVEDATAIRQEN` define FIFO and interrupt state.

## Control Flow
Probe allocates state, requests the IRQ, maps the register resource, initializes a one-channel mailbox controller with polling txdone, installs a zero-argument OF translator, and registers the controller. Startup enables the receive-data interrupt. Send writes the 32-bit message to `MAIL1_WRT` under a spinlock. The IRQ handler drains all available `MAIL0_RD` entries and delivers each word to the mailbox client. Last-tx-done checks that mailbox 1 is not full, also under the lock. Shutdown disables receive interrupts.

## Dependencies
The driver depends on OF compatible `brcm,bcm2835-mbox`, one IRQ from device tree, MMIO register access, mailbox controller APIs, and spinlocks. It also includes DMA mapping headers because firmware mailbox users commonly pass bus addresses, although this file only sends the 32-bit value.

## Integration Points
Device tree clients request the only channel with no mailbox arguments. Clients send a single `u32` value and receive `u32` replies. TX completion is mailbox polling with a 5 ms poll period.

## Risks
The send path does not check FIFO fullness itself; it relies on mailbox polling and framework throttling. IRQ parsing uses `irq_of_parse_and_map()` directly in the request call, so invalid IRQ mapping produces a failed request rather than a distinct platform IRQ error. All payload interpretation is delegated to clients.

## Test/Build Signals
Build should validate the simple one-channel controller and OF translator. Runtime checks include successful interrupt registration, `mailbox enabled` probe log, full FIFO polling behavior, reply draining in IRQ context, and no-argument mailbox specifier rejection when arguments are present.
