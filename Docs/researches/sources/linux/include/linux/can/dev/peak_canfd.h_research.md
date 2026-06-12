# Research: sources/linux/include/linux/can/dev/peak_canfd.h

## Purpose
Defines PEAK System uCAN command and message wire formats for micro-CAN based adapters, including timing commands, filters, status, errors, and CAN/CAN FD TX/RX frames.

## Important APIs/Data Structures
Macros define uCAN command opcodes, message types, timing field masks, filter flags, options, error bits, and message flags. Packed structures include command headers, slow/fast timing commands, filters, TX abort, error counter write, options, generic message, RX/TX messages, error messages, and status messages.

## Control Flow
Inline helpers extract opcodes, channels, DLCs, and status/error flags, or construct little-endian opcode/channel fields for outgoing commands.

## Dependencies
Relies on endian conversion helpers and packed layout attributes made available by kernel headers included by consumers.

## Integration Points
Used by PEAK CAN FD adapter drivers to encode commands sent to firmware and decode messages received from hardware.

## Risks
The structures are hardware ABI. Packing, little-endian fields, and bit masks must match firmware exactly. Miscomputed DLC/channel fields can route frames to the wrong channel.

## Test/Build Signals
Tests should validate encoded command bytes, decoded status/error flags, timing field bounds, filter row limits, and RX/TX frame parsing against known firmware traces.
