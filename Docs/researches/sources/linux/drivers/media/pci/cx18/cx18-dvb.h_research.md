# Research: sources/linux/drivers/media/pci/cx18/cx18-dvb.h

## Purpose
This header exposes the cx18 DVB registration interface for transport-stream capable cards.

## Important APIs/Data Structures
It includes `cx18-driver.h` for `struct cx18_stream` and declares `cx18_dvb_register(struct cx18_stream *stream)` and `cx18_dvb_unregister(struct cx18_stream *stream)`.

## Control Flow
There is no internal flow. Stream registration code calls `cx18_dvb_register()` when creating the TS/DVB device, and cleanup paths call `cx18_dvb_unregister()`.

## Dependencies
The header depends on the central driver header, which supplies DVB-related structures and stream definitions.

## Integration Points
It is the boundary between generic stream setup and the DVB implementation in `cx18-dvb.c`. The mailbox path also depends on the `stream->dvb` data initialized by registration.

## Risks
The declarations are simple, but including the heavy central header can propagate build dependencies. Incorrect call ordering around stream allocation or cleanup would be caught in the implementation rather than here.

## Test/Build Signals
Successful build confirms the stream type is visible. Runtime test signals are DVB adapter creation and release for cards with `CX18_HW_DVB`.
