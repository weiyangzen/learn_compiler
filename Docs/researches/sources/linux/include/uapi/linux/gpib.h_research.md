# Research: sources/linux/include/uapi/linux/gpib.h

## Purpose
This header defines common General Purpose Interface Bus status bits, event bits, EOS handling flags, bus control lines, and parallel-poll encoding constants used by GPIB user APIs.

## Important APIs and Data Structures
`GPIB_MAX_NUM_BOARDS` and `GPIB_MAX_NUM_DESCRIPTORS` size board and descriptor spaces. `enum ibsta_bit_numbers` and `enum ibsta_bits` define the traditional `ibsta` status word. `enum eos_flags`, `bus_control_line`, `ppe_bits`, and `gpib_events` describe end-of-string behavior, hardware line state, parallel poll, and asynchronous events.

## Control Flow
The file has no functions. User-space flow is status driven: GPIB operations update an `ibsta`-style word, event masks select conditions of interest, and bus-control or EOS flags configure how later read/write or poll operations behave.

## Dependencies
This header is self-contained and uses plain C integer constants.

## Integration Points
It is paired with `gpib_ioctl.h`, which carries the ioctl payload structures. Driver code and user libraries use this file to interpret board status, event notifications, and GPIB bus-control semantics.

## Risks
Many constants reflect legacy GPIB library behavior, so bit positions are compatibility-sensitive. Confusing bit numbers with bit masks or mixing EOS and event flags can lead to incorrect waits or premature read termination.

## Test and Build Signals
Build coverage comes from GPIB user libraries and drivers including the header. Runtime signals include expected `ibsta` values after transfers, waits that wake on requested events, correct EOS termination, and parallel-poll behavior matching configured PPE bits.
