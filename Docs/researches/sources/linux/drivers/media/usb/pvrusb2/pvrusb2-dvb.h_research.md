# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-dvb.h

## Purpose
Defines the PVRUSB2 DVB adapter structures, buffer sizing, DVB attach callback contract, and creation API.

## Important APIs/Data Structures
- `PVR2_DVB_BUFFER_COUNT` is 32 and `PVR2_DVB_BUFFER_SIZE` is `PAGE_ALIGN(0x4000)`.
- `struct pvr2_dvb_adapter` embeds a `pvr2_channel`, DVB adapter/demux/dmxdev/net objects, frontend pointers, I2C client handles, feed/thread state, mutex, waitqueue, and buffer array.
- `struct pvr2_dvb_props` contains `frontend_attach` and `tuner_attach` callbacks.
- Declares `pvr2_dvb_create()`.

## Control Flow
No executable logic. The structures describe how `pvrusb2-dvb.c` owns a context channel and manages DVB data flow.

## Dependencies
Includes DVB frontend, demux, net, dmxdev headers, and PVRUSB2 context definitions.

## Integration Points
Included by device descriptors to store per-device DVB attach callbacks and by the DVB implementation itself.

## Risks
The fixed buffer count/size is part of runtime memory use and throughput behavior. The adapter struct exposes many fields used directly by attach callbacks, increasing coupling.

## Test/Build Signals
DVB-enabled builds validate type availability and callback signatures. Runtime memory use should reflect 32 transport buffers per active DVB stream.
