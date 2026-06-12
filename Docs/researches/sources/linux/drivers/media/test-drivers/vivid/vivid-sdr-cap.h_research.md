# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-sdr-cap.h

## Purpose
`vivid-sdr-cap.h` declares SDR capture tuner/frequency, format, processing, and vb2 queue APIs.

## Important APIs/Data Structures
It exports frequency-band, get/set frequency, get/set tuner, enum/get/set/try format, `vivid_sdr_cap_process()`, and `extern const struct vb2_ops vivid_sdr_cap_qops`.

## Control Flow
The SDR ioctl table can dispatch tuner/frequency/format operations through these declarations. The vb2 queue uses `vivid_sdr_cap_qops`, and the SDR kthread calls the process function for buffer data generation.

## Dependencies
It assumes V4L2 file/frequency/tuner/format and vb2 types plus `struct vivid_dev`/`struct vivid_buffer` are visible from includers.

## Integration Points
Included by `vivid-sdr-cap.c`, controls, and kthread-related vivid code.

## Risks
Public prototypes must remain aligned with ioctl table signatures. `vivid_sdr_cap_process()` assumes a properly prepared vb2 buffer and initialized SDR state.

## Test/Build Signals
Build detects signature drift. Runtime validation is successful SDR device ioctl dispatch and streaming.
