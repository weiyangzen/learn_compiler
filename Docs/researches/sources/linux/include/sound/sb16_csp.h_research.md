# Research: sources/linux/include/sound/sb16_csp.h

## Purpose
This header defines support structures for the Sound Blaster 16 ASP/AWE32 CSP coprocessor, including firmware program indices, operation callbacks, runtime state, QSound controls, and hwdep creation.

## Important APIs/Data Structures
The program enum indexes known CSP firmware blobs such as mu-law, A-law, and ADPCM init/playback/capture. `struct snd_sb_csp_ops` provides use/unuse, autoload, start, stop, and QSound transfer callbacks. `struct snd_sb_csp` stores the parent `snd_sb`, exclusive-use flag, codec/function metadata, accepted PCM capabilities, current mode/runtime width/channels, version, running flag, ops, QSound state/controls, access mutex, and firmware pointers. `snd_sb_csp_new` creates the hwdep interface.

## Control Flow
SB16 CSP support creates a hwdep device tied to the parent SB DSP. A user or PCM path claims the CSP, autoloads the needed firmware for the requested PCM format/mode, starts processing with width/channels, optionally transfers QSound position changes, stops processing, and releases exclusive ownership.

## Dependencies
The header includes `sound/sb.h`, `sound/hwdep.h`, Linux firmware support, and the SB16 CSP UAPI header.

## Integration Points
It extends the Sound Blaster DSP layer with firmware-assisted codec and QSound processing. The hwdep interface exposes CSP control to userspace or higher-level driver paths.

## Risks
Firmware lifetime and exclusive-use state must be carefully managed. Accepted format/rate/channel fields must match the loaded program. QSound state uses separate locking from general CSP access. Parent `snd_sb` teardown must not race active CSP use.

## Test/Build Signals
Build signals are SB16 CSP-enabled builds. Runtime signals include hwdep creation, firmware load/autoload success, exclusive open behavior, PCM format acceptance, start/stop operation, and QSound control updates.
