# Research: sources/linux/drivers/media/pci/saa7134/Kconfig

## Purpose
This Kconfig file defines the build options for Philips SAA713x PCI video capture cards and optional ALSA audio, remote control, DVB/ATSC, and GO7007 MPEG encoder support.

## Important APIs/Data Structures
- `VIDEO_SAA7134` is the base V4L2 PCI driver option.
- `VIDEO_SAA7134_ALSA` enables DMA audio support through ALSA.
- `VIDEO_SAA7134_RC` enables remote-controller support and defaults to enabled.
- `VIDEO_SAA7134_DVB` enables DVB/ATSC support and selects many frontend/tuner helpers with autoselect.
- `VIDEO_SAA7134_GO7007` enables GO7007 encoder integration.

## Control Flow
There is no runtime flow. These options control which modules are built and which optional feature objects are linked by the local Makefile.

## Dependencies
The base driver depends on `VIDEO_DEV`, `PCI`, and `I2C` and selects videobuf2 DMA scatter-gather, tuner, tveeprom, CRC32, and optional subdevices. Feature options add dependencies on `SND`, `RC_CORE`, `DVB_CORE`, or `VIDEO_GO7007`.

## Integration Points
The local Makefile uses these symbols to add the base `saa7134` composite object, `saa7134-empress`, `saa7134-alsa`, `saa7134-dvb`, `saa7134-go7007`, and optional `saa7134-input.o`.

## Risks
The RC option has a mixed built-in/module constraint to avoid `RC_CORE=m` with `VIDEO_SAA7134=y`. DVB support relies on a large set of optional subdrivers; with autoselect disabled, card-specific frontend support may be missing.

## Test/Build Signals
Configuration should produce module names stated in help text: `saa7134`, `saa7134-alsa`, and `saa7134-dvb` where enabled. Dependency mistakes generally surface as Kconfig visibility issues or link errors for optional feature symbols.
