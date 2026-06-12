# Research: sources/linux/include/linux/platform_data/dma-mv_xor.h

## Purpose
This header defines platform data for Marvell XOR DMA engines. It supplies channel capability masks for a platform device named `mv_xor`.

## Important APIs/data structures
- `MV_XOR_NAME` defines the platform-device name string.
- `struct mv_xor_channel_data` contains a DMA capability mask for one channel.
- `struct mv_xor_platform_data` points to an array of channel descriptors.

## Control flow
Platform code creates an `mv_xor` device and passes channel data. The driver reads each channel capability mask during probe and registers DMA engine channels with the supported operation set.

## Dependencies
The header includes DMA engine capability-mask definitions and Marvell MBUS definitions.

## Integration points
Marvell platform setup, the mv_xor DMA engine driver, and async_tx/DMA clients integrate through the advertised capability masks.

## Risks
The platform data does not carry an explicit channel count, so the driver/platform contract must define array length elsewhere. Incorrect capability masks can advertise unsupported operations or hide working hardware features.

## Test/build signals
Build signals include DMA engine and MBUS header availability. Runtime validation should check mv_xor probe, channel registration, and successful accelerated XOR/memcpy operations for the advertised caps.
