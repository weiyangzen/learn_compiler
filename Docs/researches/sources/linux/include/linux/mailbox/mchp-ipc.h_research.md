# Research: sources/linux/include/linux/mailbox/mchp-ipc.h

## Purpose
Defines Microchip IPC mailbox message and SBI channel metadata shared by mailbox controller and client code.

## Important APIs/Data Structures
`struct mchp_ipc_msg` contains a `u32 *buf` and `u16 size`. `struct mchp_ipc_sbi_chan` stores TX/RX buffer bases, message buffers, physical addresses for each buffer, aggregated and per-direction IRQs, channel ID, and maximum message size.

## Control Flow
Clients describe a message buffer with `mchp_ipc_msg`. Controller/channel setup uses `mchp_ipc_sbi_chan` to map TX/RX memory and IRQ resources before transmitting or receiving messages.

## Dependencies
Includes `linux/mailbox_controller.h` and `linux/types.h` for mailbox framework types, fixed-width integers, and physical addresses.

## Integration Points
Used by Microchip IPC mailbox implementations and clients sharing SBI channel memory and interrupts.

## Risks
Message `size` must not exceed `max_msg_size`. Virtual and physical buffer addresses must remain synchronized. IRQ fields distinguish aggregated, MP, and MC interrupts and must match hardware routing.

## Test/Build Signals
Tests should validate channel setup, max-size enforcement, TX/RX buffer addressing, IRQ handling, and round-trip message transfer.
