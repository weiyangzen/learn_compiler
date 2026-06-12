# Research: sources/linux/drivers/tty/ehv_bytechan.c

## Purpose
This file implements the ePAPR hypervisor byte channel driver for PowerPC systems. It provides three related interfaces over hypervisor byte channels: optional early `udbg` console output, a normal kernel console backed by the byte channel selected as `/chosen/stdout`, and TTY devices that expose byte channels to userspace as `ttyEHV*`.

## Important APIs and Data Structures
- `struct ehv_bc_data` stores per-channel state: device pointer, `tty_port`, hypervisor handle, RX/TX IRQs, transmit spinlock, circular transmit buffer, head/tail indexes, and TX IRQ enabled state.
- Hypervisor I/O wrappers include `local_ev_byte_channel_send()`, `ehv_bc_console_byte_channel_send()`, `ehv_bc_tx_dequeue()`, and direct calls to `ev_byte_channel_poll()`/`ev_byte_channel_receive()`.
- Console integration uses `ehv_bc_console`, `ehv_bc_console_write()`, `ehv_bc_console_device()`, and `ehv_bc_console_init()`.
- TTY integration uses `ehv_bc_ops`, `ehv_bc_tty_port_ops`, RX/TX IRQ handlers, platform probe `ehv_bc_tty_probe()`, and device init `ehv_bc_init()`.
- Optional early console support defines `udbg_init_ehv_bc()` when `CONFIG_PPC_EARLY_DEBUG_EHV_BC` is enabled.

## Control Flow
Console initialization runs at `console_initcall()`, finds `/chosen/stdout` if it is compatible with `epapr,hv-byte-channel`, extracts the byte-channel handle and IRQ, registers `ttyEHV` as a preferred console, and registers a console that spins until output is sent. Device initialization later counts compatible byte-channel nodes, allocates the `bcs` array, allocates/registers a dynamic TTY driver, and registers a platform driver for byte-channel nodes.

Platform probe reads the `hv-handle`, maps the stdout handle to TTY index 0 and other handles to increasing indexes, parses RX/TX IRQs, initializes the port, and registers `/dev/ttyEHVN`. Opening a TTY activates the port, requests RX/TX IRQs, disables TX IRQ by default, and stores channel state in `tty->driver_data`. RX IRQs poll available bytes, reserve flip-buffer room, receive from the hypervisor, insert data into the TTY flip buffer, and push it. Writes copy data into the per-channel circular buffer under spinlock, then call `ehv_bc_tx_dequeue()` to send as much as possible; if data remains because the hypervisor buffer is full, the TX IRQ is enabled until space becomes available.

## Dependencies
The file depends on PowerPC ePAPR hypercall APIs from `asm/epapr_hcalls.h`, optional `asm/udbg.h`, device-tree helpers, IRQ mapping, platform devices, Linux TTY/console/flip-buffer APIs, circular-buffer macros, and spinlocks. Kconfig dependencies require `PPC_EPAPR_HV_BYTECHAN` and select `EPAPR_PARAVIRT`; early output additionally depends on `PPC_EARLY_DEBUG_EHV_BC`.

## Integration Points
The driver binds to device-tree nodes compatible with `epapr,hv-byte-channel`. It integrates with `/chosen/stdout` for console selection, the TTY core through a dynamic real-raw TTY driver, and the PowerPC early debug path through `udbg_putc` when configured. `drivers/tty/Makefile` builds it as `ehv_bytechan.o` for `CONFIG_PPC_EPAPR_HV_BYTECHAN`.

## Risks
Byte channels cannot disable their own interrupts, so the driver emulates interrupt enable state with kernel IRQ enable/disable calls and a `tx_irq_enabled` flag; mismatches can cause lost TX wakeups or unbalanced IRQ state. RX handling assumes the TTY layer can usually accept the advertised byte count; if not, already-read bytes can be dropped. Console and early console writes spin on `EV_EAGAIN`, which is appropriate for printk paths but can hang if the hypervisor never drains. The static TTY index assignment relies on probe order and a single stdout mapping.

## Test/Build Signals
Build signals include successful PowerPC builds with `CONFIG_PPC_EPAPR_HV_BYTECHAN` and optional early debug configuration. Runtime signals include console registration logs for the stdout byte channel, `/dev/ttyEHV0` using the stdout handle, additional `ttyEHVN` devices for compatible nodes, RX/TX IRQs firing, printk output over the byte channel, and early `udbg` output when the configured handle is valid.
