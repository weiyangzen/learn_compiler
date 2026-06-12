# Research: sources/linux/drivers/input/touchscreen/migor_ts.c

## Purpose

This file implements the Renesas Migo-R I2C touchscreen driver. It enables/disables a simple controller over I2C, handles a threaded interrupt, reads one status page, and reports single-touch X/Y events.

## Important APIs/Data Structures

- `struct migor_ts_priv` stores the I2C client, input device, and IRQ number.
- `migor_ts_ena_seq` and `migor_ts_dis_seq` are fixed controller command sequences.
- `migor_ts_isr()` performs I2C page reads and decodes position/event fields.
- `migor_ts_open()` sends the enable sequence; `migor_ts_close()` disables IRQ while sending the disable sequence.
- PM callbacks only configure IRQ wake when the device may wake the system.

## Control Flow

Probe manually allocates private state and an input device, sets fixed X/Y ranges, requests a low-triggered threaded IRQ, registers input, and marks the device wake-capable. Opening sends the enable sequence. The IRQ handler writes index 0, reads 16 bytes, extracts Y from bytes 8/9, X from 10/11, and the event from byte 12, swaps X/Y for reporting, and emits press/repeat or release. Closing sends the disable sequence while the IRQ is disabled.

## Dependencies

The driver depends on I2C, threaded IRQs, input core, wakeup PM helpers, and fixed board/controller protocol knowledge.

## Integration Points

It binds to I2C ID `migor_ts`. The board must supply a valid IRQ line and controller wiring. Userspace receives a single-touch I2C input device named after the client.

## Risks

The controller command sequences and byte offsets are hard-coded. Close disables the IRQ only around the I2C disable command, so open/close races should be considered with threaded IRQ completion. The driver uses manual allocation rather than device-managed cleanup. Coordinate axes are intentionally swapped, which must match board orientation.

## Test/Build Signals

Build requires I2C and input support. Runtime checks should verify the enable sequence length, page read size, press/repeat/release event decoding, swapped coordinate orientation, IRQ wake behavior, and remove cleanup.
