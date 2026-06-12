# Research: sources/linux/include/linux/armada-37xx-rwtm-mailbox.h

## Purpose
This header defines the mailbox message payload shapes used by the Armada 37xx rWTM BIU mailbox driver.

## Important APIs and Data Structures
`struct armada_37xx_rwtm_tx_msg` contains a 16-bit command and sixteen 32-bit argument slots. `struct armada_37xx_rwtm_rx_msg` contains a 32-bit return value and sixteen 32-bit status slots.

## Control Flow
There is no inline control flow. Producers fill a transmit message, send it through the mailbox driver, and consumers interpret the corresponding receive message fields according to command-specific firmware protocol rules.

## Dependencies
The header includes `linux/types.h` for `u16` and `u32`. Message semantics depend on the Armada 37xx rWTM firmware and mailbox transport implementation.

## Integration Points
The structures integrate mailbox clients with the Armada 37xx secure firmware mailbox. They are likely passed as mailbox payloads between kernel drivers and the rWTM service.

## Risks
The fixed arrays provide no per-command length metadata, so caller and firmware must agree on how many arguments/status words are valid. Endianness and packing assumptions should match the mailbox implementation. Misinterpreting `retval` versus status words can lead to false success or failure handling.

## Test and Build Signals
Build signals are Armada mailbox clients including this header. Runtime signals include successful command submission, expected firmware return values, and command-specific validation of argument and status slots.
