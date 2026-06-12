# Research: sources/linux/drivers/misc/ibmasm/lowlevel.h

## Purpose
Defines Condor service-processor PCI IDs, interrupt registers, mailbox/MFA helpers, and UART/SP interrupt control operations for IBM ASM low-level hardware access.

## Important APIs/Data Structures
Constants include IBM vendor/device IDs, MFA address extraction, mailbox-full and no-MFA markers, inbound/outbound queue ports, SP/UART interrupt masks, interrupt status/control registers, and Scout COM base offsets. Inline helpers test pending interrupts, enable/disable SP or UART interrupts, read/write inbound/outbound MFAs, validate MFAs, and convert an MFA into an `i2o_message` pointer.

## Control Flow
`get_mfa_outbound()` polls up to eleven reads for a valid outbound MFA. `get_mfa_inbound()` reads the inbound queue and returns zero if the mailbox is full. Interrupt control helpers modify the mask bits in the control register; enabling clears mask bits and disabling sets them.

## Dependencies
Includes `<asm/io.h>` and requires `struct i2o_message` to be visible to consumers that call `get_i2o_message()`.

## Integration Points
Used by PCI probe/remove for interrupt enablement, `lowlevel.c` for I2O send/receive, and `uart.c` for Scout COM B registration and UART interrupt control.

## Risks
MMIO offsets and bit semantics are hardware-specific. The MFA-to-pointer conversion trusts firmware-provided addresses after masking low bits. The retry loop in `get_mfa_outbound()` is short and has no delay, so transient firmware latency can appear as no valid MFA.

## Test/Build Signals
Runtime signals include SP interrupts becoming visible after `enable_sp_interrupts()`, valid MFA exchange, UART interrupts working when enabled, and no spurious handling for unrelated shared IRQs.
