# Research: sources/linux/drivers/media/rc/iguanair.c

## Purpose
This file implements a USB IR receiver/transmitter driver for IguanaWorks transceivers. It supports raw receive, raw transmit, transmitter mask selection, carrier programming, suspend/resume, and firmware feature discovery.

## Important APIs/Data Structures
`struct iguanair` stores rc and USB device state, firmware version/features, RX enable state, DMA buffers, IN/OUT interrupt URBs, a completion for command responses, TX overflow flag, carrier, command packet, and names. `struct packet` and `struct send_packet` describe the device protocol. Commands include version, buffer size, features, send, execute, overflow, and receiver on/off.

## Control Flow
Probe validates interrupt endpoints, allocates coherent buffers and URBs, submits the RX URB, sends a NOP and feature queries, rejects firmware older than 0x0205, configures rc-core callbacks, defaults carrier to 38 kHz and mask to zero, and registers the rc device. RX URB completion distinguishes control responses from seven-byte raw sample packets, completes pending commands, reports overflow, or stores raw events. Transmit converts microsecond durations into carrier periods, splits long durations into 7-bit payload bytes, sends the packet, and returns overflow errors if firmware reports them.

## Dependencies
It depends on USB interrupt URBs/coherent DMA, completions, rc-core raw RX/TX APIs, and USB input ID helpers.

## Integration Points
The USB ID table binds `1781:0938`. rc-core invokes open/close to enable or disable the receiver, `tx_ir` to send raw buffers, and setters for carrier and transmitter mask. Suspend disables the receiver and kills URBs; resume restarts RX and restores receiver state.

## Risks
Command completion is shared between RX control responses and OUT NOP behavior, so missing responses cause timeouts. TX buffer sizing is bounded by firmware-reported buffer size capped to 152 bytes. Carrier calculation depends on firmware cycle-overhead values. The RX path always parses seven sample bytes when `len >= 7`, so unexpected packet framing must remain separated by the control-response check.

## Test/Build Signals
Build under `CONFIG_IR_IGUANA`. Runtime validation should check firmware version rejection, feature query, rc registration, raw receive events at 21 us resolution, receiver open/close, carrier/mask setters, successful TX, TX overflow reporting, suspend/resume, and disconnect cleanup.
