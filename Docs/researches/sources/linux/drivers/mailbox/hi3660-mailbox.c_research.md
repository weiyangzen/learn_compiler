# Research: sources/linux/drivers/mailbox/hi3660-mailbox.c

## Purpose
This driver implements the HiSilicon Hi3660 mailbox controller with up to 32 channels. It sends eight-word messages by configuring source/destination interrupt bits and triggering the peer processor.

## Important APIs/Data Structures
- `struct hi3660_mbox` owns the device, MMIO base, 32 mailbox channels, per-channel IRQ metadata, and controller.
- `struct hi3660_chan_info` stores destination and acknowledgement IRQ bit numbers for each logical channel.
- `hi3660_mbox_ops` implements startup and send.
- `hi3660_mbox_xlate()` consumes three mailbox cells: channel index, destination IRQ, and acknowledgement IRQ.

## Control Flow
Probe maps the mailbox registers, initializes 32 channels with their index in `con_priv`, installs OF translation, and registers the controller through a core initcall platform driver. Translation validates the channel index and stores the IRQ bits. Startup unlocks the IPC block and acquires the hardware channel by waiting for idle state and setting the ack source bit. Send first checks ready/ack state, clears the destination interrupt mask, programs destination and automatic ACK mode, writes eight data words, and triggers transfer by writing the ack bit to the send register.

## Dependencies
The driver depends on platform MMIO, OF compatible `hisilicon,hi3660-mbox`, mailbox controller APIs, atomic polling helpers, delays, and early platform driver registration through `core_initcall`.

## Integration Points
Clients specify channel and IRQ bit assignments in device tree. The driver is transmit-oriented in this file: it does not request an IRQ or implement receive delivery. ACK handling is performed by polling state registers before the next send.

## Risks
Startup can timeout if the IPC lock does not clear or the channel never becomes idle. Send assumes an eight-word payload. There is no shutdown path to release channel ownership. Because no txdone callback is registered, clients rely on send-side state checks rather than mailbox framework completion reporting.

## Test/Build Signals
Build should validate OF translation and core initcall registration. Runtime tests should cover invalid channel rejection, unlock retry behavior, acquire timeout, ACK polling after a previous transfer, and correct writes to destination, mode, data, and send registers.
