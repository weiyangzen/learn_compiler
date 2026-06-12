# Research: sources/linux/sound/pci/echoaudio/indigodjx.c

## Purpose
This wrapper builds the Echoaudio Indigo DJx ExpressCard-style variant. It selects Indigo-family behavior with vmixer and four analog output busses, but composes with the Express-specific DSP clock code.

## Important APIs/Data Structures
Important definitions include `ECHOCARD_INDIGO_DJX`, pipe indexes with 8 playback pipes, bus indexes with 4 analog outputs, firmware indexes for `loader_dsp.fw` and `indigo_djx_dsp.fw`, `snd_echo_ids`, and `pcm_hardware_skel`. The PCM skeleton includes 64 kHz in addition to 32/44.1/48/88.2/96 kHz.

## Control Flow
The file defines the card macros, includes `indigodjx_dsp.c` for initialization, includes `indigo_express_dsp.c` for sample-rate/vmixer/common Express logic, then includes `echoaudio_dsp.c` and `echoaudio.c`. Runtime behavior is mostly supplied by those included files.

## Dependencies
It depends on firmware `ea/loader_dsp.fw` and `ea/indigo_djx_dsp.fw`, Express clock constants in `echoaudio_dsp.h`, and the common Echoaudio driver headers. It uses PCI ID `0x1057:0x3410` with Echo subsystem `0x00E0`.

## Integration Points
`indigodjx_dsp.c` supplies only `init_hw()` and mixer defaults; `indigo_express_dsp.c` supplies rate selection and vmixer helpers. The generic Echoaudio layer uses the wrapper's topology to expose 4-channel playback.

## Risks
The split between DJx initialization and Express shared code is order-sensitive. The PCM rate table must stay consistent with `indigo_express_dsp.c`, which only accepts 32/44.1/48/64/88.2/96 kHz.

## Test/Build Signals
Build the module and ensure both included DSP files compile together. Runtime signals include Express firmware loading, accepted 64 kHz control-register programming, and 4-output vmixer playback.
