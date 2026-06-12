# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-sdr-cap.c

## Purpose
`vivid-sdr-cap.c` implements software-defined radio capture for vivid. It exposes SDR formats and tuner/frequency ioctls, manages an SDR capture kthread, and synthesizes IQ sample buffers.

## Important APIs/Data Structures
Exports include `vivid_sdr_cap_qops`, frequency/tuner helpers, SDR format ioctls, and `vivid_sdr_cap_process()`. Key data structures are `struct vivid_format`, `struct v4l2_frequency_band`, `struct vivid_dev`, `struct vivid_buffer`, and SDR fields such as ADC/RF frequencies, sample format, FM deviation, and fixed-point phases.

## Control Flow
The vb2 queue validates one-plane sample buffers and starts a dedicated `%s-sdr-cap` kthread. The thread computes due buffer count from `sdr_adc_freq` and `SDR_CAP_SAMPLES_PER_BUF`, handles resync, dequeues one buffer, fills it through `vivid_sdr_cap_process()`, timestamps, and returns it. Frequency setters clamp ADC/RF values to advertised bands and request resync when ADC frequency changes during streaming. Format setters choose CU8 or CS8 unless the queue is busy.

## Dependencies
It depends on kthreads/freezer/jiffies/math64/fixed-point arithmetic, V4L2 common/event/dv-timings, vivid core, and control definitions.

## Integration Points
Control creation supplies the FM deviation control. The SDR device ioctl table uses the frequency/tuner/format helpers, and its vb2 queue uses `vivid_sdr_cap_qops`.

## Risks
Timing depends directly on `sdr_adc_freq`; zero or invalid frequencies would break division, so defaults must be valid before streaming. Fixed-point math and phase normalization are sensitive to overflow and signed modulo behavior. Format buffer sizes assume two bytes per IQ sample for both formats.

## Test/Build Signals
Runtime checks include SDR format enumeration, busy-queue format rejection, ADC/RF frequency clamping, sample cadence changing with ADC frequency, nonblank IQ data in CU8/CS8, and error-injection queue behavior.
