# Research: sources/linux/drivers/mfd/ipaq-micro.c

## Purpose
This built-in platform driver manages the Compaq iPAQ h3xxx Atmel microcontroller companion. It implements the serial framing protocol, dispatches synchronous and asynchronous messages, and registers child devices for backlight, battery, keys, touchscreen, and LEDs.

## Important APIs/Data Structures
`struct ipaq_micro` holds UART/SDLC MMIO bases, spinlock, current message, queue, RX/TX protocol state, callbacks, and device metadata. `ipaq_micro_tx_msg()` exports asynchronous queued transmit. The frame format starts with SOF, then a combined ID/length byte, payload, and checksum.

## Control Flow
Probe maps UART and SDLC resources, resets communication, requests the shared serial IRQ, initializes lock and queue, registers MFD cells, then reads firmware version and EEPROM data. The IRQ handler services RX and TX status; RX bytes feed a state machine, and complete messages either complete synchronous requests or call keyboard/touchscreen callbacks.

## Dependencies
It depends on platform MMIO resources, SA1100-style UART register definitions from mach headers, IRQ handling, MFD core, completions and list queues from the iPAQ micro header, and built-in platform registration.

## Integration Points
Child drivers communicate through exported message helpers and callback registration in `struct ipaq_micro`. The driver name is `ipaq-h3xxx-micro` and suppresses bind attributes.

## Risks
The protocol state machine silently drops frames with bad checksum. TX interrupt handling disables TIE after draining the current buffer, so queued messages depend on RX completion flow to trigger the next TX.

## Test/Build Signals
Runtime signals include grabbing the serial IRQ, version string logging, EEPROM dump logging, and child devices for the five microcontroller functions.
