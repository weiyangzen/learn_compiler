# Research: sources/linux/sound/pci/echoaudio/layla20.c

## Purpose
This wrapper builds the Echoaudio Layla20 driver. It selects the Echogals family and enables monitor, external ASIC, input gain, output nominal level, super-interleave, S/PDIF digital I/O, output clock switching, and MIDI.

## Important APIs/Data Structures
Important definitions are `ECHOCARD_LAYLA20`, feature macros, 22 pipe/bus indexes spanning analog and digital I/O, `card_fw` for DSP and ASIC images, `snd_echo_ids`, and `pcm_hardware_skel`. PCM supports 8-bit through 32-bit formats, 8 kHz to 50 kHz, up to 2 channels, and standard Echoaudio buffer/period constraints.

## Control Flow
The wrapper defines card topology and includes `layla20_dsp.c`, `echoaudio_dsp.c`, `echoaudio.c`, and `midi.c`. Probe, firmware loading, DSP/ASIC initialization, PCM, controls, and MIDI device creation are provided by included implementation.

## Dependencies
It depends on `ea/layla20_dsp.fw` and `ea/layla20_asic.fw`, rawmidi headers for MIDI support, and the shared Echoaudio driver headers. It targets the DSP 56301 Layla20 PCI/subsystem ID.

## Integration Points
`layla20_dsp.c` provides external-box ASIC checks, word/super clock handling, input gains, output clock control, and S/PDIF flags. `midi.c` integrates raw MIDI with the common IRQ service path.

## Risks
Layla20 ASIC status can be flaky enough that the DSP file uses repeated tests; external box disconnection is therefore a normal failure mode. Output clock and MIDI paths add more state that must be restored after firmware reload.

## Test/Build Signals
Build signals are successful compilation with MIDI and ASIC feature gates. Runtime signals include DSP and ASIC firmware loading, three-of-five ASIC status success, PCM at supported rates, word/super clock controls, S/PDIF mode, and rawmidi duplex creation.
