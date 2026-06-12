# Research: sources/linux/sound/drivers/opl3/opl3_lib.c

## Purpose
`opl3_lib.c` provides the low-level ALSA OPL2/OPL3/OPL4-FM control library: register writes, chip detection, hardware timers, hwdep device setup, sequencer device creation, and resource cleanup.

## Important APIs/data structures
- `snd_opl2_command()` and `snd_opl3_command()` implement timing-safe register writes.
- `snd_opl3_detect()` probes the FM timer/status behavior and identifies OPL2 vs OPL3 when hardware is auto-detected.
- `snd_opl3_timer1/2_*()` expose AdLib timers through ALSA timer devices.
- `snd_opl3_create()` is the exported constructor for drivers that own OPL ports.
- `struct snd_opl3` is initialized with port resources, locks, timers, hwdep callbacks, and optional seq device state.

## Control flow
Creation allocates and initializes `struct snd_opl3`, selects the command routine, requests I/O ports unless requested otherwise, probes the chip, registers an ALSA codec device, creates timer devices when requested, creates a hwdep interface, resets the chip, and optionally creates a sequencer device. Cleanup frees proc/seq/hwdep-owned state through ALSA device lifetime and releases I/O regions.

## Dependencies
The file depends on ALSA core, timer, hwdep, seq-device APIs, Linux I/O port operations, module configuration for sequencer support, and `opl3_voice.h` for synth reset/write hooks.

## Integration points
Exported `snd_opl3_create()` is used by card drivers and by OPL4 creation for the FM block. The hwdep interface uses `snd_opl3_open/ioctl/release` and, with sequencer support, `snd_opl3_write` for patch loading. The sequencer device uses `SNDRV_SEQ_DEV_ID_OPL3`.

## Risks
Detection relies on timer behavior that comments note may not be wired on all compatible boards. Register writes require strict delays/serialization, so lock or timing changes can break hardware. Creation mixes several ALSA device registrations; error unwinding must keep ownership aligned. OPL4 creation re-enables OPL4 after OPL3 initialization because reset can disable the wavetable block.

## Test/build signals
Build with `CONFIG_SND_OPL3_LIB` and with OPL4 selecting the same library. Runtime signals include successful I/O region claims, chip detection logs, visible hwdep and optional timer devices, valid `SNDRV_DM_FM_IOCTL_*` behavior, and no leaked regions after device removal.
