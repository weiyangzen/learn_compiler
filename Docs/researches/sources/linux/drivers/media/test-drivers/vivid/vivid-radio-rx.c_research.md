# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-radio-rx.c

## Purpose
`vivid-radio-rx.c` implements vivid radio receiver file operations and tuner ioctls, including RDS block readout, polling, frequency-band enumeration, hardware seek emulation, and tuner state reporting.

## Important APIs/Data Structures
Exports include `vivid_radio_rx_read()`, `vivid_radio_rx_poll()`, `vivid_radio_rx_enum_freq_bands()`, `vivid_radio_rx_s_hw_freq_seek()`, `vivid_radio_rx_g_tuner()`, and `vivid_radio_rx_s_tuner()`. It uses `struct v4l2_rds_data`, `struct v4l2_frequency_band`, `struct v4l2_hw_freq_seek`, `struct v4l2_tuner`, and receiver fields in `struct vivid_dev`.

## Control Flow
RDS read rejects control-mode RDS, serializes ownership per filehandle, initializes RDS data, computes the current RDS block from elapsed time, blocks or returns `-EWOULDBLOCK` until data is available, injects signal-quality-based errors/skips, and copies blocks to userspace. Tuner query reports capabilities and signal/subchannel state. Hardware seek validates mode/range and computes the next channel spacing target, but in the listed code returns success without storing the calculated frequency.

## Dependencies
It depends on V4L2 common/event/dv-timings, scheduler signal handling, delay APIs, vivid core, controls, common radio helpers, and RDS generator constants.

## Integration Points
RDS generation is shared with TX via `dev->rds_gen`. Controls from `vivid-ctrls.c` choose block I/O vs control mode, seek behavior, RBDS, and reception enabled state. Frequency state is managed through `vivid-radio-common.c`.

## Risks
RDS read ownership can return `-EBUSY` until the same filehandle continues reading. Signal quality deliberately corrupts blocks, which is expected but can confuse tests. `vivid_radio_rx_s_hw_freq_seek()` appears not to assign `dev->radio_rx_freq`, so seek may validate without moving the tuner.

## Test/Build Signals
Runtime signals include blocking/nonblocking RDS reads, poll readiness, tuner capabilities matching RDS mode, signal/subchannel changes by frequency, and hardware seek tests verifying whether frequency actually changes.
