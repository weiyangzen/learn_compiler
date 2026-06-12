# Research: sources/linux/sound/drivers/opl4/opl4_mixer.c

## Purpose
`opl4_mixer.c` adds ALSA mixer controls for OPL4 FM and wavetable playback volumes. The controls map user volume values to OPL4 mixer attenuation registers.

## Important APIs/data structures
- `snd_opl4_ctl_info()` exposes two integer channels with range 0-7.
- `snd_opl4_ctl_get()` reads an OPL4 mixer register and inverts attenuation to user volume.
- `snd_opl4_ctl_put()` writes the inverted left/right values to a mixer register.
- `snd_opl4_controls[]` defines `FM Playback Volume` and `Wavetable Playback Volume`.
- `snd_opl4_create_mixer()` registers both controls and updates the card mixer name.

## Control flow
During OPL4 creation, `snd_opl4_create_mixer()` appends `,OPL4` to the mixer name and registers the two controls. Get/put operations serialize register access with `reg_lock`, read or write `OPL4_REG_MIX_CONTROL_FM` or `OPL4_REG_MIX_CONTROL_PCM`, and return whether a put changed the hardware value.

## Dependencies
The file depends on `opl4_local.h`, ALSA control APIs, and the low-level `snd_opl4_read/write()` helpers.

## Integration points
`opl4_lib.c` calls `snd_opl4_create_mixer()` after detection and embedded OPL3 setup. User space sees standard ALSA mixer controls on the card.

## Risks
The control uses `strcat(card->mixername, ",OPL4")`, so it assumes enough space in the mixer name buffer. The hardware value is attenuation while the user value is volume; inversion must remain consistent between get and put. Values are masked to 3 bits rather than rejected if out of range.

## Test/build signals
Build as part of `snd-opl4-lib`. Runtime checks should confirm both mixer controls appear, get reflects register contents, put changes the expected OPL4 mixer registers, and left/right values stay within 0-7.
