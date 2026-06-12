# Research: sources/linux/sound/ppc/pmac.h

## Purpose
This header defines the shared structures, model enum, callbacks, and exported function prototypes for the PowerMac ALSA driver family.

## Important APIs/Data Structures
- `struct pmac_dbdma` stores coherent DBDMA command memory, DMA bus addresses, aligned command pointer, and command count.
- `struct pmac_stream` represents one playback or capture stream with DBDMA state, ALSA substream, period metadata, and current constraint masks.
- `enum snd_pmac_model` identifies AWACS, Screamer, Burgundy, DACA, Tumbler, and Snapper models.
- `struct snd_pmac` is the central card state for device-tree data, model capabilities, MMIO resources, IRQs, PCM, beep, mixer controls, and codec callbacks.
- `struct pmac_keywest` describes codec I2C binding data for Keywest-backed codecs.
- Prototypes expose PMAC creation, PCM creation, beep, suspend/resume, codec init, Keywest, and automute helpers.

## Control Flow
The header itself has no executable flow. It defines the contract used by `powermac.c` to create a card, `pmac.c` to manage common runtime state, and codec/mixer files to install callbacks and controls.

## Dependencies
It includes ALSA control/PCM headers, AWACS hardware definitions, Linux ADB/PMU/CUDA/NVRAM/TTY headers, Open Firmware, DBDMA, and PowerMac feature APIs. Conditional PM support and ADB controller support change available fields and prototypes.

## Integration Points
All listed PowerMac source files include this header directly or indirectly. The callback fields in `struct snd_pmac` are the main integration mechanism between common DMA/IRQ code and codec-specific AWACS, Burgundy, DACA, and Tumbler code.

## Risks
Because `struct snd_pmac` centralizes lifetime and hardware state, field semantic changes can affect many files. Callback pointers must be initialized before common code invokes them. `PMAC_SUPPORT_AUTOMUTE` is defined unconditionally here, so automute-related assumptions are compiled into the codec paths.

## Test/Build Signals
Header correctness is reflected by successful compilation of the full `snd-powermac` composite object. Runtime validation comes through all model-specific init paths, PCM playback/capture, beep attachment, Keywest codec binding, and automute callbacks.
