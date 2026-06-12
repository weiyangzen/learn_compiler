# Research: sources/linux/drivers/misc/ibmasm/i2o.h

## Purpose
Defines the IBM ASM I2O-style message wrapper used to transport dot commands through service-processor message frame addresses.

## Important APIs/Data Structures
`struct i2o_header` is a packed header with version, flags, size, target, initiator fields, function, and context. `I2O_HEADER_TEMPLATE` supplies default header values. `struct i2o_message` contains the header and payload pointer field. Constants define the 4 KiB message size and command payload capacity.

## Control Flow
`outgoing_message_size()` clamps data size to the command capacity, computes total bytes including the header, and rounds up to 32-bit words as required by I2O. `incoming_data_size()` converts the incoming header word count back to bytes.

## Dependencies
Uses fixed-width integer types and is included by `lowlevel.c` together with `lowlevel.h`.

## Integration Points
`ibmasm_send_i2o_message()` uses the template and outgoing size helper before copying dot-command data to the inbound MFA. The interrupt handler uses `incoming_data_size()` to size received data before dot-command dispatch.

## Risks
The packed layout and size units must match service-processor firmware expectations. `struct i2o_message` declares `void *data`, but low-level code treats `&message->data` as the start of an inline payload area in MMIO space. Incorrect size conversion can truncate or overrun dot commands.

## Test/Build Signals
Runtime signals include successful command send/response cycles, valid incoming message dispatch, and no send failures due to bad MFA or oversized command buffers.
