# Research: sources/linux/include/sound/pxa2xx-lib.h

## Purpose
This header declares shared PXA2xx PCM and AC97 helper functions used by platform and ASoC drivers.

## Important APIs/Data Structures
PCM APIs include hw_params, trigger, pointer, prepare, open, close, DMA preallocation, and ASoC component wrappers such as `pxa2xx_soc_pcm_new`, `open`, `close`, `hw_params`, `prepare`, `trigger`, and `pointer`. AC97 APIs include register read/write, warm/cold reset, finish reset, hardware suspend/resume, platform probe/remove, and modem register reads `pxa2xx_ac97_read_modr` and `pxa2xx_ac97_read_misr`.

## Control Flow
PXA2xx audio drivers wire these functions into PCM or ASoC component operation tables. Stream setup configures DMA in hw_params, prepare arms the stream, trigger starts/stops it, and pointer reports DMA progress. AC97 probe/reset establishes codec communication, while suspend/resume preserves controller state.

## Dependencies
The header includes ALSA UAPI types and Linux platform-device declarations, and forward-declares PCM and ASoC structures.

## Integration Points
It bridges PXA2xx platform audio, ASoC component drivers, DMA-backed PCM, AC97 codec access, and a touchscreen user of AC97 modem registers.

## Risks
PCM and ASoC wrappers must maintain consistent runtime state. AC97 reset sequencing is hardware-sensitive. Modem register access from another driver creates a cross-subsystem dependency on AC97 controller lifetime.

## Test/Build Signals
Build signals are PXA2xx PCM/ASoC/AC97 users compiling. Runtime signals include stream open/prepare/trigger/pointer correctness, DMA buffer allocation, AC97 codec read/write, reset success, and suspend/resume stability.
