# Research: sources/linux/sound/core/seq/oss/seq_oss.c

Purpose

This file is the module and device-registration front end for ALSA OSS sequencer emulation. It registers `/dev/sequencer` and `/dev/music` OSS minors, creates proc reporting, registers an OSS synth sequencer-device driver, and forwards file operations into the internal OSS sequencer implementation.

Important APIs/Data Structures

- `seq_oss_synth_driver` is a `struct snd_seq_driver` for `SNDRV_SEQ_DEV_ID_OSS` synth registration.
- `seq_oss_f_ops` exposes open, release, read, write, poll, ioctl, compat ioctl, and llseek handlers.
- `odev_open`, `odev_release`, `odev_read`, `odev_write`, `odev_ioctl`, and `odev_poll` adapt Linux file operations to `seq_oss_devinfo` operations.
- `register_device`/`unregister_device` manage OSS sequencer and music minor registrations.

Control Flow

`alsa_seq_oss_init` registers OSS devices, registers proc entries, creates the OSS sequencer kernel client, registers the OSS synth driver, then initializes synth state. Open chooses synth or music mode based on inode minor and calls `snd_seq_oss_open`. Other file operations fetch `file->private_data` and call the corresponding internal helper. Exit unregisters in reverse order.

Dependencies

It depends on ALSA OSS minor registration, sequencer-device driver registration, procfs when configured, `seq_oss_device.h`, and `seq_oss_synth.h`. Compatibility ioctl support depends on `<linux/compat.h>` and `CONFIG_COMPAT`.

Integration Points

This is the external entry point for the OSS sequencer layer. It integrates kernel file operations with `seq_oss_init.c`, read/write logic in `seq_oss_rw.c`, ioctl handling in `seq_oss_ioctl.c`, and synth-device discovery in `seq_oss_synth.c`.

Risks

Registration ordering matters because device nodes can be opened only after the system client exists. The shared `register_mutex` protects open/close/ioctl state, but `SNDCTL_SEQ_SYNC` is allowed outside the mutex and must remain safe. Proc and minor cleanup must handle partial init failures.

Test/Build Signals

Build with `CONFIG_SND_SEQUENCER_OSS` and optionally `CONFIG_COMPAT`/`CONFIG_SND_PROC_FS`. Runtime signals are successful module load/unload, presence of OSS sequencer/music devices, valid open/read/write/ioctl dispatch, and proc entry creation when enabled.
