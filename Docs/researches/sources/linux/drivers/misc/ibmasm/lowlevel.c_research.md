# Research: sources/linux/drivers/misc/ibmasm/lowlevel.c

## Purpose
Implements low-level I2O/MFA transport and the shared interrupt handler for IBM ASM service processors.

## Important APIs/Data Structures
Public functions are `ibmasm_send_i2o_message()` and `ibmasm_interrupt_handler()`. It uses the static I2O header template, `struct service_processor`, `struct command`, `struct i2o_message`, and low-level MFA helpers from `lowlevel.h`.

## Control Flow
Sending sizes the current command's dot-command buffer, rejects buffers claiming more than allocated size, clamps to I2O capacity, obtains an inbound MFA, copies the I2O header and command payload to MMIO, and posts the MFA back to the inbound queue. The IRQ handler first verifies an SP interrupt is pending. It handles remote mouse/keyboard interrupts if present, then obtains an outbound MFA, dispatches valid I2O payload data through `ibmasm_receive_message()`, returns the MFA to the outbound queue, and reports handled.

## Dependencies
Depends on `i2o.h`, `dot_command.h`, `remote.h`, `lowlevel.h`, MMIO copy/read/write helpers, and interrupt framework types.

## Integration Points
Called by command execution to send all dot commands. Registered by `module.c` as the PCI shared IRQ handler. It bridges hardware interrupts to remote input and dot-command dispatch.

## Risks
If `get_mfa_inbound()` returns no frame, command send fails and the command layer marks failure. Interrupt processing assumes the outbound MFA maps to a valid I2O message. Remote input is handled before command/event dispatch, so long input loops could delay protocol messages.

## Test/Build Signals
Runtime signals include successful inbound MFA posting, outbound message dispatch, valid heartbeat/event/command-response handling, and IRQs returning `IRQ_NONE` when unrelated shared interrupts arrive.
