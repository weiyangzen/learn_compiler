# Research: sources/linux/sound/soc/intel/boards/bytcht_nocodec.c

## Purpose
This machine driver exposes Baytrail/Cherrytrail I2S signals on boards without an ASoC-managed codec, such as MinnowBoard Max and UP boards. It lets the SST platform create audio paths to a dummy codec/low-speed connector.

## Important APIs/Data Structures
- Simple DAPM widgets `Mic` and `Speaker` represent external connector endpoints.
- `dais` has media and deep-buffer FE links plus one `SSP2-LowSpeed Connector` BE with dummy codec components.
- `constraints_48000` and `aif1_ops` force FE streams to 48 kHz.

## Control Flow
Probe sets `bytcht_nocodec_card.dev`, registers the card, and stores it as platform data. The BE fixup forces the link to 48 kHz stereo S24_LE and explicitly configures CPU SSP2 as two-slot 24-bit I2S.

## Dependencies
The file depends on ASoC core, PCM params, and SST Atom DPCM controls. It has no external codec dependency.

## Integration Points
The platform driver name and alias are `bytcht_nocodec`. Its routes expose `ssp2 Tx/Rx` to dummy codec pins and the board connector.

## Risks
Because no codec driver manages power, jack detection, or analog routing, the driver is only appropriate for connector/signal-access boards. Enabling it by default on consumer devices would expose an audio card without real codec management.

## Test/Build Signals
Build should require only ASoC/SST support. Runtime success is card registration and creation of 48 kHz-only media/deep-buffer PCMs with the SSP2 BE configured as I2S.
