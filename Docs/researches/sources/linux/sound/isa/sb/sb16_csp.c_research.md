# Research: sources/linux/sound/isa/sb/sb16_csp.c

## Purpose
This file implements ALSA hwdep support for the SB16ASP/AWE32 Creative Signal Processor. It detects the CSP chip, loads user-supplied RIFF/CSP microcode or kernel firmware blobs, controls codec start/stop/pause/restart, exposes status through proc, and adds QSound mixer controls when a QSound decoder is loaded.

## Important APIs/data structures
- `snd_sb_csp_new()` detects the chip and creates the `SB16-CSP` hwdep interface.
- `struct snd_sb_csp` is allocated here and populated with operation callbacks used by `sb16_main.c`.
- `struct riff_header` and `struct desc_header` describe the CSP RIFF microcode format parsed by `snd_sb_csp_riff_load()`.
- Firmware names are declared for `sb16/mulaw_main.csp`, `sb16/alaw_main.csp`, and IMA ADPCM init/playback/capture blobs.
- Hwdep ioctls include `INFO`, `LOAD_CODE`, `UNLOAD_CODE`, `START`, `STOP`, `PAUSE`, and `RESTART`.

## Control flow
Detection writes and reads CSP registers under `chip->reg_lock`, verifies register echo behavior, checks a version in the `0x10..0x1f` range, and resets the DSP afterward. Manual loading validates a RIFF header, finds the requested `func` block, consumes `init` blocks followed by one `main` block, downloads microcode byte-by-byte through DSP commands, fills accepted format/rate/channel metadata, and marks the CSP loaded. Autoload maps PCM formats to built-in firmware and marks the CSP auto-loaded. Starting mutes PCM mixer volume, sets run mode and sample type, optionally enables QSound parameters, then records runtime width/channels; stop reverses the running state and restores volume.

## Dependencies
The code depends on the SB DSP command helpers from `sb_common.c`, mixer access from `sb_mixer.c`, ALSA hwdep/control/proc APIs, firmware loading, and UAPI definitions from `sound/sb16_csp.h`. `sb16_main.c` calls the `ops` table to autoload and run CSP codecs during PCM open/prepare/close.

## Integration points
`snd_sb_csp_new()` is exported and called by the SB16 card probe when `CONFIG_SND_SB16_CSP` and the `csp` module parameter are enabled. The CSP `ops` table is consumed by SB16 PCM paths for codec autoload, `csp_use()`, `csp_start()`, `csp_stop()`, and interrupt-time QSound transfer. QSound controls are normal ALSA mixer controls named `3D Control - Switch` and `3D Control - Space`.

## Risks
This file performs user-buffer parsing and firmware downloads into old DSP hardware, so length checks and copy failures are important. `snd_sb_csp_unuse()` blindly decrements `used`, relying on open/close symmetry. Hardware protocol constants are partly undocumented. QSound position updates are transferred from interrupt context and rely on locking around `q_lock` and SB register access. Firmware absence disables autoloaded compressed formats at runtime.

## Test/build signals
Build signals are `CONFIG_SND_SB16_CSP`, firmware declarations, and the exported `snd_sb_csp_new()` symbol. Runtime success is visible through the `cspD<device>` proc entry, hwdep name `CSP vX.Y`, loaded/running state flags, QSound mixer controls for QSound microcode, and successful use of mu-law, A-law, or IMA ADPCM PCM formats through SB16 PCM paths.
