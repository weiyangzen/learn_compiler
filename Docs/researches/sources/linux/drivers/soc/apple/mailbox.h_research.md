# Research: sources/linux/drivers/soc/apple/mailbox.h

## Purpose
Declares the internal Apple mailbox message format, mailbox object, and API used by Apple SoC coprocessor protocols such as RTKit.

## Important APIs/data structures
`struct apple_mbox_msg` encodes a 96-bit message as `u64 msg0` and `u32 msg1`. `struct apple_mbox` stores device/register state, hardware description pointer, IRQs, locks, TX completion, RX callback, and callback cookie. Declared functions cover acquisition, start/stop, polling, and sending.

## Control flow
The header defines the callback-driven flow: a client gets a mailbox, sets `rx` and `cookie`, starts the mailbox, sends messages, and receives inbound messages through the callback or explicit polling.

## Dependencies
Depends on Linux device and type headers. It also forward-declares `struct apple_mbox_hw` by pointer without exposing variant details.

## Integration points
Included by `mailbox.c` and `rtkit-internal.h`. It is local to the Apple SoC driver directory rather than a public include path, so it primarily supports in-directory protocol libraries.

## Risks
Changing `struct apple_mbox` layout affects both the implementation and RTKit internals. The callback pointer is not guarded by registration helpers, so clients must set it before messages arrive.

## Test/build signals
Build failures in `mailbox.c` or `rtkit.c` expose declaration mismatches. Runtime signals are successful RTKit message delivery.
