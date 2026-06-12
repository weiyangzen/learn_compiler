# Research: sources/linux/drivers/media/radio/radio-si476x.c

## Purpose
`radio-si476x.c` is the V4L2 radio cell driver for Silicon Labs Si4761/Si4764/Si4768 MFD devices. It exposes AM/FM tuning, seek, RDS block readout, tuner status, custom Si476x controls, and debugfs status blobs on top of the Si476x core/MFD command API.

## Important APIs/Data Structures
`struct si476x_radio` owns the V4L2/video/control state, pointer to `struct si476x_core`, current operation vtable, debugfs root, and audio mode. `struct si476x_radio_ops` abstracts FM vs AM command sets. `si476x_bands[]` defines FM and AM V4L2 ranges using 62.5 Hz low-frequency units. Custom controls cover RSSI/SNR/tune-error thresholds, AM power-line harmonics, phase diversity mode, and inter-chip link status.

## Control Flow
Probe obtains the MFD core, registers V4L2, creates controls based on AM/diversity capability, sets device caps, registers the video node, and creates debugfs files. Open powers the chip up on first handle, syncs regmap property ranges, initializes the FM/AM vtable, pretunes, then applies controls. Frequency set chooses AM/FM by range, changes chip function if needed, clamps, and calls the selected tune command. Hardware seek validates the range, updates seek properties, switches function, and calls `seek_start`. Read/poll expose RDS FIFO data from the core.

## Dependencies
This file depends on V4L2 core/control/event APIs, debugfs, regmap/regcache, Si476x MFD core APIs, Si476x media interface types, kfifo/waitqueue state owned by the core, and platform-driver binding.

## Integration Points
It is a platform child of the Si476x MFD core. It relies on the core for locking, power transitions, command transport, RDS FIFO population, chip capability helpers, and register-map access. Userspace sees a V4L2 radio device and debugfs binary status files.

## Risks
The vtable must match the active chip function; missed `si476x_radio_change_func()` calls can dispatch wrong commands. Some debugfs readers check `rds_blckcnt` before calling unrelated ops, which may suppress AGC/RSQ on AM paths. RDS properties are cached while in AM mode because they are inaccessible. Power transitions and first-open setup are complex and must avoid deadlocks with control setup.

## Test/Build Signals
Build requires the Si476x MFD/core headers and V4L2. Runtime validation includes first-open power-up, AM/FM function switching, successful seek/tune, RDS read/poll, custom control reads/writes, diversity controls on capable chips, debugfs files returning expected report sizes, and clean power-down on final close.
