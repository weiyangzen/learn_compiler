# Research: sources/linux/drivers/media/radio/radio-miropcm20.c

## Purpose
`radio-miropcm20.c` is a V4L2 radio driver for the Miro PCM20 ISA-era radio tuner. It depends on the ALSA `snd-miro` ACI mixer interface for tuner commands and implements additional RDS handling by bit-banging the ACI RDS register.

## Important APIs/Data Structures
The central state is `struct pcm20`, containing `v4l2_device`, `video_device`, a V4L2 control handler, RDS controls, current frequency, audio mode, ACI pointer, mutex, and an RDS polling thread. Important helpers include `rds_waitread()`, `rds_write()`, `rds_cmd()`, and `pcm20_setfreq()`. V4L2 entry points expose tuner query/set, frequency query/set, mute, RDS controls, event subscription, and read-side polling through controls.

## Control Flow
Module init obtains the ACI device with `snd_aci_get_aci()`, registers the V4L2 device, creates mute and RDS controls, initializes mono/stereo state, tunes the default frequency, and registers `/dev/radioX`. Open starts `pcm20_thread()` for the first file handle; release stops it on the final close. The thread polls RDS status every two seconds, reads station name, PTY/TA/TP/MS, and radio text, sanitizes control strings, and clears controls after repeated no-RDS intervals.

## Dependencies
This file uses V4L2 core, controls, events, file handles, kernel threads, ISA I/O accessors, and `<sound/aci.h>`. The hardware path depends on the `snd-miro` ALSA driver exposing `struct snd_miro_aci`.

## Integration Points
It integrates with userspace as a V4L2 radio node and with ALSA/ACI for all hardware tuning, mute, stereo, and RDS transactions. RDS is surfaced via standard V4L2 RDS receiver controls.

## Risks
RDS timing is fragile: the code documents a required 1 microsecond delay to avoid bit errors. Most hardware errors return generic `-EIO` or are ignored during polling. The singleton `pcm20_card` assumes one device. The driver cannot function unless `snd-miro` is loaded first.

## Test/Build Signals
Build requires V4L2, ACI, and the target radio config. Runtime signals include successful registration log, `/dev/radioX`, correct tune/mute behavior, RDS control updates, and clean thread shutdown on close/unload.
