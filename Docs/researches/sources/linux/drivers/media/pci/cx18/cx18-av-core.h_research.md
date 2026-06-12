# Research: sources/linux/drivers/media/pci/cx18/cx18-av-core.h

## Purpose
This header defines the internal contract for the CX23418 integrated A/V decoder subdevice. It names decoder video/audio input selectors, decoder register offsets, decoder state, and the callable functions implemented by the A/V core, firmware, audio, and VBI support files.

## Important APIs/Data Structures
`enum cx18_av_video_input` encodes composite, S-Video, and component routing values. `enum cx18_av_audio_input` encodes serial and analog audio inputs. `struct cx18_av_state` embeds the V4L2 subdevice, decoder control handler, current standard, input selections, audio mode/frequency, revision, initialization state, and slicer line timing offsets. The exported prototypes include register access helpers (`cx18_av_read*`, `cx18_av_write*`, `cx18_av_and_or*`), `cx18_av_std_setup()`, `cx18_av_probe()`, `cx18_av_loadfw()`, audio setup hooks, and VBI format/decode hooks.

## Control Flow
Other files include this header to configure the A/V decoder during PCI probe, first-open firmware load, input changes, video standard changes, VBI mode changes, and control updates. The header itself has no runtime flow, but its state fields are mutated by decoder core/audio/VBI implementation and read by higher-level ioctl and file paths.

## Dependencies
It depends on V4L2 device/control headers and forward-declares `struct cx18`. It also publishes raw hardware register addresses used by `cx18-av-firmware.c`, `cx18-av-vbi.c`, and the A/V core implementation outside this work item.

## Integration Points
`struct cx18` embeds `struct cx18_av_state` and stores `sd_av`, the active V4L2 subdevice pointer. Card tables use the enum input values to map board connectors to decoder routes. Ioctl, controls, and first-open initialization call into the declared functions through direct calls or V4L2 subdev operations.

## Risks
The register constants and encoded route values are hardware ABI. A wrong value can silently route the wrong connector, break audio clocking, or corrupt VBI decoding. The slicer offset comments are especially important because off-by-one line mapping will produce plausible but wrong VBI line numbers.

## Test/Build Signals
Compile failures here would appear across most cx18 files because this is a shared header. Runtime signals include successful A/V decoder subdevice registration, correct input switching, stable audio mode detection, and valid sliced/raw VBI output after standard changes.
