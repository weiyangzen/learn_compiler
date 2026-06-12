# Research: sources/linux/sound/pci/cs5535audio/cs5535audio_pm.c

## Purpose

`cs5535audio_pm.c` implements sleep suspend and resume support for the CS5535audio driver. It powers down the AC97 link, saves active DMA PRD pointers, resets the AC link on resume, restores stream setup, and resumes the AC97 codec.

## Important APIs and Data Structures

- `snd_cs5535audio_stop_hardware()` writes `ACC_CODEC_CNTL_LNK_SHUTDOWN` to shut down the AC link.
- `snd_cs5535audio_suspend()` moves the card to `SNDRV_CTL_POWER_D3hot`, suspends AC97, saves PRD registers for active DMA streams, then shuts down hardware.
- `snd_cs5535audio_resume()` writes `ACC_CODEC_CNTL_LNK_WRM_RST`, waits for `PRM_RDY_STS`, calls active substream `prepare()`, restores PRD registers, resumes AC97, and returns the card to D0.
- `SIMPLE_DEV_PM_OPS(snd_cs5535audio_pm, ...)` exposes the device PM ops consumed by the core PCI driver.

## Control Flow

Suspend is card-centric: retrieve the card from device drvdata, obtain `struct cs5535audio`, suspend codec state, iterate over both DMA engines, and save only active stream PRD values. Resume resets the AC link, polls readiness with a short timeout, then iterates active DMA streams to reprogram AC97 rates via each substream's prepare callback and restore the hardware PRD register before resuming the codec.

## Dependencies

The file depends on Linux PM integration, PCI/device drvdata, delay helpers, ALSA power-state APIs, AC97 suspend/resume helpers, and CS5535audio register/DMA abstractions from `cs5535audio.h`.

## Integration Points

`cs5535audio.c` installs `snd_cs5535audio_pm` into `pci_driver.driver.pm` under `CONFIG_PM_SLEEP`. PCM code supplies DMA ops and substream prepare callbacks used during resume. The core probe sets PCI drvdata to the ALSA card, which this file expects.

## Risks

The resume path calls `substream->ops->prepare()` directly for active streams; that assumes the substream ops are still valid and that prepare is safe during device resume. Timeouts log AC link readiness failures but continue. DMA command state is not restarted here; actual initiation is left to trigger paths, so stream recovery depends on ALSA PM sequencing.

## Test and Build Signals

Build signals are inclusion only when `CONFIG_PM_SLEEP` is enabled. Runtime signals include suspend/resume without AC link timeout logs, restored playback/capture after resume, preserved PRD pointer programming for active streams, and correct ALSA power-state transitions D0 to D3hot to D0.
