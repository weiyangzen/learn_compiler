# Research: sources/linux/include/linux/platform_data/ams-delta-fiq.h

## Purpose
Defines fixed offsets into the Amstrad Delta FIQ buffer shared by FIQ code and drivers handling GPIO interrupt sources.

## Important APIs/Data Structures
Macros such as `FIQ_MASK`, `FIQ_STATE`, `FIQ_KEYS_CNT`, `FIQ_GPIO_INT_MASK`, interrupt counters, and `FIQ_CIRC_BUFF` describe positions in the FIQ buffer/header.

## Control Flow
FIQ handler code and regular drivers use the same offsets to exchange interrupt masks, state, key counts, pending IRQ state, SIR codes, counters, and circular-buffer data.

## Dependencies
No includes are required.

## Integration Points
Used by Amstrad Delta platform drivers for keyboard, modem, hook switch, and other GPIO interrupt sources serviced through FIQ.

## Risks
These constants are an implicit binary layout. Any producer/consumer disagreement corrupts FIQ communication. The offsets are not type-safe and expose no buffer size constraints beyond naming.

## Test/Build Signals
Build Amstrad Delta platform support. Runtime signals include correct FIQ event delivery, key-buffer accounting, missed-key counts, and interrupt counters.
