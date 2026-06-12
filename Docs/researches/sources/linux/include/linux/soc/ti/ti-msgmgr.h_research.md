# Research: sources/linux/include/linux/soc/ti/ti-msgmgr.h

## Purpose
Defines the Texas Instruments Message Manager message container used with mailbox channels.

## Important APIs/Data Structures
`struct ti_msgmgr_message` contains payload length, buffer pointer, optional RX channel for polled responses, and RX timeout in milliseconds.

## Control Flow
A client fills the message and passes it to `mbox_send_message()`. If a response is expected through polling, `chan_rx` and `timeout_rx_ms` guide the Message Manager implementation.

## Dependencies
Depends on mailbox channel types and SoC-specific Message Manager mailbox implementations that define maximum message sizes.

## Integration Points
TI SCI and other K3 firmware clients use Message Manager mailboxes to send command buffers and receive responses.

## Risks
The buffer length must fit the SoC mailbox slot size, commonly 64 or 128 bytes. Missing RX channel or too-short timeout can make synchronous firmware calls fail.

## Test/Build Signals
Build signals are TI Message Manager clients compiling. Runtime signals include mailbox sends succeeding, responses received on the expected channel, and timeout behavior matching firmware latency.
