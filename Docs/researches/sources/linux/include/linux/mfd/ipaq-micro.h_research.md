# Research: sources/linux/include/linux/mfd/ipaq-micro.h

## Purpose
This header defines the Compaq iPAQ microcontroller MFD protocol state, message format, receive parser states, message IDs, asynchronous callbacks, and transmit helper wrappers.

## Important APIs/Data Structures
Constants define TX/RX buffer sizes, start-of-frame byte, and message IDs for version, keyboard, touchscreen, EEPROM, thermal sensor, LED, battery, SPI, backlight, codec, and display control. `enum rx_state` describes the receive state machine. `struct ipaq_micro_txdev`, `struct ipaq_micro_rxdev`, `struct ipaq_micro_msg`, and `struct ipaq_micro` hold transmit/receive buffers, current message, queue, lock, MMIO bases, version, and key/touchscreen callbacks. APIs include `ipaq_micro_tx_msg`, `ipaq_micro_tx_msg_sync`, and `ipaq_micro_tx_msg_async`.

## Control Flow
The serial/SDLC receive interrupt parser advances through SOF, ID/length, data, and checksum states. Callers submit messages to the queue; synchronous sends wait for the completion, while asynchronous sends rely on later completion/callback behavior. Key and touchscreen events can arrive outside a request/response transaction.

## Dependencies
It depends on spinlocks, completions, and linked lists. The implementation owns the low-level serial/MMIO handling and queue processing.

## Integration Points
iPAQ child drivers for battery, input, touchscreen, LED/backlight, EEPROM/SPI, and display/codec controls use the common message protocol and callbacks exposed here.

## Risks
`ipaq_micro_tx_msg_sync` waits unconditionally after queueing; callers must not use it where completion cannot occur. RX/TX buffers are fixed-size and require length validation. Parser checksum/state bugs can desynchronize the protocol, and asynchronous callbacks must respect their event data lifetimes.

## Test/Build Signals
Build signal is compilation of iPAQ micro MFD and children. Runtime signals include version message success, queued synchronous responses, asynchronous key/touchscreen callbacks, checksum error recovery, and no transmit queue stalls.
