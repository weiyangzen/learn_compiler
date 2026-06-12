# Research: sources/linux/drivers/media/usb/hdpvr/hdpvr.h

## Purpose
Defines the shared HD PVR driver contract: constants, device state, buffer state, option state, firmware/control values, enums, and cross-file function prototypes.

## Important APIs/Data Structures
- `struct hdpvr_options` stores video/audio input, bitrate, GOP, audio codec, and picture-control values.
- `struct hdpvr_device` is the central state object shared by core, video, control, and I2C modules.
- `struct hdpvr_buffer` represents one USB bulk URB buffer.
- `struct hdpvr_video_info` captures hardware-reported signal dimensions and FPS.
- Enums describe device status, buffer status, video/audio inputs, bitrate modes, and GOP modes.

## Control Flow
The header does not execute logic, but it defines state transitions used by `hdpvr-video.c` (`STATUS_IDLE`, `STATUS_STREAMING`, `STATUS_SHUTTING_DOWN`, etc.) and request constants used by `hdpvr-control.c`.

## Dependencies
Includes Linux USB, I2C, mutex/workqueue, videodev2, V4L2 device/control headers, and IR I2C platform data.

## Integration Points
Included by all HD PVR C files. It establishes the prototypes for hardware control, video registration, queue cancellation, buffer allocation/free, and optional I2C registration.

## Risks
Because this header centralizes shared mutable state, changes can affect probe, streaming, controls, and disconnect together. The copied source includes a duplicated comment line in the low-pass-filter documentation but no semantic impact. Prototypes are unconditional even though I2C definitions are conditional in the C file, relying on call-site guards.

## Test/Build Signals
Compiler type-checking across all HD PVR objects is the main signal. A good build confirms the struct layout supports all users and that enum/control constants match the USB control helpers.
