# Research: sources/linux/drivers/media/pci/cx88/cx88-dsp.c

## Purpose

This file implements lightweight fixed-point DSP helpers for cx88 audio stereo/SAP detection. It reads RDS/audio samples from the cx88 audio FIFO, estimates magnitudes at standard-specific pilot frequencies using the Goertzel algorithm, and returns V4L2 tuner subchannel flags for A2, A2M, and EIAJ modes, with BTSC left as unsupported.

## Important APIs/Data Structures

- Frequency constants such as `FREQ_A2_CARRIER`, `FREQ_A2_STEREO`, `FREQ_A2_DUAL`, `FREQ_EIAJ_*`, and `FREQ_BTSC_*` encode target tones in fixed-point radians.
- `int_cos()` provides a fixed-point cosine approximation used by the Goertzel coefficient calculation.
- `int_goertzel()`, `freq_magnitude()`, and `noise_magnitude()` calculate tone and noise power from sampled audio data.
- `detect_a2_a2m_eiaj()` interprets carrier, stereo, dual, and noise magnitudes according to `core->tvaudio`.
- `read_rds_samples()` reads recent samples from the `SRAM_CH27` audio RDS FIFO.
- `cx88_dsp_detect_stereo_sap()` is the exported entry point returning `V4L2_TUNER_SUB_*` flags or `UNSET`.

## Control Flow

- Callers enter `cx88_dsp_detect_stereo_sap()` with a configured `cx88_core`.
- The function first verifies that the audio RDS FIFO is enabled and that RDS mode is active in `AUD_CTL`.
- It waits at least 500 ms after the last audio-standard change to avoid classifying unstable samples.
- Samples are allocated and read from the SRAM RDS FIFO using the current FIFO pointer and fixed line geometry.
- Detection dispatches by `core->tvaudio`: A2/A2M/EIAJ use `detect_a2_a2m_eiaj()`, BTSC calls `detect_btsc()` but currently returns `UNSET`, and unsupported standards leave the result unset.
- Allocated samples are freed before returning the detected tuner subchannel flags.

## Dependencies

- The file depends on `cx88_core`, `cx88_sram_channels`, register access macros, audio standard constants such as `WW_BG`, and register bits such as `EN_FMRADIO_EN_RDS`.
- Kernel helpers include integer square root, fixed-width arithmetic, `do_div`, `kmalloc`/`kfree`, `jiffies`, and time comparison helpers.
- Media-facing output uses V4L2 tuner subchannel flags.
- Audio FIFO layout depends on `AUD_RDS_LINES` and the SRAM channel definitions provided by the cx88 core.

## Integration Points

- TV audio code can call `cx88_dsp_detect_stereo_sap()` to update tuner stereo/SAP status after a norm or audio-standard change.
- `cx88-core.c` starts audio DMA and the RDS FIFO that this file samples from.
- The detection result feeds V4L2 tuner state by returning `V4L2_TUNER_SUB_MONO`, `V4L2_TUNER_SUB_STEREO`, or dual-language flags.
- Module parameter `dsp_debug` controls debug prints for frequency magnitudes and classification results.

## Risks

- Detection thresholds are heuristic and depend on sample timing, FIFO contents, and analog signal quality. False mono/stereo classifications are possible.
- `detect_btsc()` is explicitly not implemented and returns `UNSET`, so BTSC SAP/stereo detection is incomplete.
- `int_goertzel()` assumes `N * N` fits in `s32`; increasing sample counts without revisiting arithmetic can overflow intermediate assumptions.
- FIFO reading uses hardware pointer arithmetic and reads 32-bit registers into 16-bit samples. Incorrect FIFO geometry would degrade detection or read stale samples.
- The 500 ms stabilization delay means callers must tolerate temporary `UNSET` after audio-standard changes.

## Test/Build Signals

- Build signal: `cx88-dsp.o` is part of `cx88xx-objs`, so base cx88 builds validate the exported symbol.
- Runtime signal: after audio DMA/RDS enablement and a stable signal, `cx88_dsp_detect_stereo_sap()` should return non-`UNSET` for supported A2/A2M/EIAJ modes.
- Debug signal: `dsp_debug` output shows measured carrier, stereo, dual, and noise magnitudes for tuning threshold issues.
- Negative signal: BTSC modes should currently return `UNSET`, which is expected from the implementation.
