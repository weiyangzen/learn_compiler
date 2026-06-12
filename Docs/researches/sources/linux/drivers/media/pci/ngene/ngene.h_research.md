# Research: sources/linux/drivers/media/pci/ngene/ngene.h

## Purpose
This header is the internal ABI for the nGene driver. It defines firmware command packets, shared-memory offsets, stream modes, DMA ring descriptors, device/channel state structures, card profile metadata, and cross-file prototypes.

## Important APIs/Data Structures
- Firmware command structs such as `FW_I2C_READ`, `FW_STREAM_CONTROL`, `FW_CONFIGURE_BUFFERS`, and the union-backed `struct ngene_command`.
- DMA/shared-memory structs including `SG_ADDR`, `BUFFER_HEADER`, `SBufferHeader`, and `SRingBufferDescriptor`.
- Runtime objects `struct ngene`, `struct ngene_channel`, `struct ngene_ci`, and `struct ngene_info`.
- Enumerations for stream IDs, stream mode bits, buffer exchange flags, hardware/software states, command opcodes, and response codes.
- Prototypes connecting `ngene-core.c`, `ngene-cards.c`, `ngene-i2c.c`, and `ngene-dvb.c`.

## Control Flow
The header has no runtime control flow, but its state enums and function-pointer types define the control model: firmware commands are serialized through `ngene_command()`, stream buffers are returned through `IBufferExchange` callbacks, and channel lifecycle moves through KS/HW state values.

## Dependencies
It depends on Linux I2C, interrupt, scatterlist, workqueue, DVB frontend/demux/net/device, DVB CA EN50221, DVB ringbuffer, and the CXD2099 CI header.

## Integration Points
All listed nGene C files include this header. Card profiles populate `struct ngene_info`; core stores and consumes it. DVB code uses `struct ngene_channel` buffers and ringbuffers. I2C code uses `struct ngene_command` and channel adapter data.

## Risks
Packed firmware structures and hard-coded shared-memory offsets must match firmware exactly. State structs are large and shared across files, so field ownership is implicit. Changes to `struct ngene_info` or channel cleanup fields can break probe/remove symmetry across files.

## Test/Build Signals
Compile-time errors in this header generally affect the whole `ngene.o` module. Runtime validation is indirect: firmware command success, stream setup, and frontend registration all depend on the command layouts and structure contracts being correct.
