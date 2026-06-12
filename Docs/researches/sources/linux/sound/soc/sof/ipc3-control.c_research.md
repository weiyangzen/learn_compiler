# Research: sources/linux/sound/soc/sof/ipc3-control.c

## Purpose
This file implements IPC3 topology control operations for SOF ALSA controls. It translates mixer, switch, enum, bytes, and extended bytes control accesses into IPC3 component set/get messages and processes firmware control notifications.

## Important APIs/data structures
The exported ops object is `tplg_ipc3_control_ops`. Core helpers include `sof_ipc3_set_get_kcontrol_data()`, `sof_ipc3_refresh_control()`, typed get/put callbacks, `_sof_ipc3_bytes_ext_get()`, `sof_ipc3_control_update()`, `sof_ipc3_widget_kcontrol_setup()`, and `sof_ipc3_set_up_volume_table()`. It uses `struct snd_sof_control`, `struct sof_ipc_ctrl_data`, `struct snd_sof_widget`, ALSA mixer/bytes/enum private structures, and SOF ABI headers.

## Control flow
Control get paths refresh dirty data from DSP when runtime PM is active, then copy cached values to ALSA userspace structures. Put paths update local IPC control data, optionally send component SET IPCs if the device is active, and report whether values changed. Extended bytes put validates TLV length, command ID, ABI magic/version, and payload size, keeps a backup, and restores known-good data on validation failure. Firmware notifications locate the target widget and kcontrol, validate size/type, update local cache or mark it dirty, then call `snd_ctl_notify_one()`.

## Dependencies
The file depends on SOF control/topology types, IPC3 private declarations, ALSA control structures, runtime PM state, user-copy helpers, and generic IPC `set_get_data` operations.

## Integration points
`ipc3-topology.c` installs this ops table in `ipc3_tplg_ops`. IPC3 RX component notifications call the `update` callback through topology ops. Widget setup uses `widget_kcontrol_setup` to push initial control state into firmware.

## Risks
Control IPCs are tied to widget setup state; missing widgets or incorrect component IDs return errors or leave cached values only. Extended bytes handling is sensitive to userspace TLV size and ABI fields. Notification size checks protect against malformed firmware messages, but unsupported component control types are rejected.

## Test/build signals
Build signals include IPC3 topology/control ops linkage. Runtime signals include working ALSA mixer/enum/bytes controls, successful control setup during widget creation, dirty volatile controls refreshing after DSP changes, and firmware control notifications generating ALSA control events.
