# Research: sources/linux/sound/pci/echoaudio/indigoio.c

## Purpose
This wrapper builds the Echoaudio Indigo IO driver variant. It enables monitor, vmixer, super-interleave, and stereo big-endian support for a compact card with stereo analog input and stereo analog output.

## Important APIs/Data Structures
Important definitions are `ECHOCARD_INDIGO_IO`, pipe indexes with 8 playback pipes and 2 analog input pipes, bus indexes with 2 output and 2 input busses, `card_fw`, `snd_echo_ids`, and `pcm_hardware_skel`. PCM supports 32/44.1/48/88.2/96 kHz with 1 to 2 channels.

## Control Flow
The wrapper includes `indigoio_dsp.c`, `echoaudio_dsp.c`, and `echoaudio.c` after defining the card topology. Included common code handles probing, firmware loading, PCM transport, monitors, and mixer/control exposure.

## Dependencies
The wrapper depends on `ea/loader_dsp.fw` and `ea/indigo_io_dsp.fw`, ALSA PCM/control APIs, and Echoaudio shared headers. It uses the Indigo family DSP loader behavior.

## Integration Points
`indigoio_dsp.c` provides internal-clock detection, no-ASIC behavior, sample-rate programming, and vmixer updates. Monitor support is enabled through macros and handled by common Echoaudio mixer code.

## Risks
This card has both monitor paths and vmixer paths, so bus index consistency matters for both input-to-output monitoring and playback routing. Missing firmware or wrong subsystem ID prevents the common probe from completing.

## Test/Build Signals
Build validation is successful Indigo IO module compilation. Runtime signals include firmware load, stereo capture/playback, monitor gain controls, vmixer gain controls, and advertised rates accepted by `set_sample_rate()`.
