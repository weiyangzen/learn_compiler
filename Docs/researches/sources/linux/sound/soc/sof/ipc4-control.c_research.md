# Research: sources/linux/sound/soc/sof/ipc4-control.c

## Purpose
`ipc4-control.c` implements IPC4 ALSA kcontrol handling for SOF topology controls. It translates volume, switch, enum, bytes, and extended bytes control operations into IPC4 module parameter messages, keeps local cached values synchronized with firmware, and dispatches firmware-originated control notifications back to ALSA userspace.

## Important APIs/data structures
- Exports `tplg_ipc4_control_ops`, the IPC4 implementation of `struct sof_ipc_tplg_control_ops`.
- Uses `struct snd_sof_control` as the ALSA/topology control wrapper and stores IPC4-specific payloads in `scontrol->ipc_control_data`.
- Uses `struct sof_ipc4_control_data` for per-control message template, control index, channel values, and binary control payload storage.
- Uses `struct sof_ipc4_control_msg_payload` for generic switch/enum/bytes parameter payloads.
- Uses `struct sof_ipc4_gain_params` for gain module volume updates, including channel mask, target value, curve type, and duration.
- Uses `struct sof_abi_hdr` for bytes controls and validates `SOF_IPC4_ABI_MAGIC` on extended binary writes.

## Control flow
- `sof_ipc4_set_get_kcontrol_data()` is the shared firmware transaction helper. It finds the widget by `scontrol->comp_id`, optionally locks `swidget->setup_mutex`, patches the module instance ID into the cached IPC4 message, skips firmware access for inactive dynamic widgets, and calls `iops->set_get_data()`.
- Volume writes update cached per-channel Q-format values, then `sof_ipc4_set_volume_data()` sends either one all-channel gain update or one IPC per differing channel.
- Switch and enum writes update cached `chanv` entries and send a generic control payload through `sof_ipc4_set_generic_control_data()`.
- Regular bytes controls copy a `sof_abi_hdr` payload from/to `snd_ctl_elem_value`; extended bytes controls parse ALSA TLV headers from user memory and can preserve a backup of the last valid IPC data for rollback after failed firmware sets.
- Get paths return cached values, but switch/enum/bytes reads refresh from firmware when `comp_data_dirty` is set and runtime PM says the device is active.
- `sof_ipc4_control_update()` handles firmware notifications by identifying the widget and matching control, updating the cached value or marking it dirty, then issuing `snd_ctl_notify_one()`.
- `sof_ipc4_widget_kcontrol_setup()` initializes all controls attached to a widget when the widget is set up.

## Dependencies
- Depends on SOF core objects from `sof-priv.h` and `sof-audio.h`, especially widget/control lists, runtime PM state, and ALSA component driver data.
- Depends on IPC4 topology structures from `ipc4-topology.h`, notably control payload, gain, and parameter ID definitions.
- Uses IPC operations through `sdev->ipc->ops->set_get_data`.
- Uses ALSA control APIs, user-copy helpers, runtime PM, and SOF gain conversion helpers such as `mixer_to_ipc()`, `ipc_to_mixer()`, `vol_compute_gain()`.

## Integration points
- Registered through `tplg_ipc4_control_ops`, referenced by `ipc4_tplg_ops.control`.
- Called by SOF topology/widget setup when controls are loaded, by ALSA kcontrol callbacks for user reads/writes, and by IPC notification dispatch for firmware control events.
- Relies on topology setup to pre-populate message templates with module ID, target, direction, and parameter ID; runtime code only patches instance ID and payload.
- Interacts with DAPM widget setup lifetime through `swidget->use_count` and `setup_mutex`.

## Risks
- Firmware access is skipped for inactive widgets, so cached values must be replayed correctly during later widget setup.
- Extended bytes writes depend on accurate TLV length and ABI header validation; mistakes can corrupt cached control data or produce firmware parameter mismatches.
- Notification matching uses module ID, instance ID, parameter ID, and control index; stale instance IDs or incorrect topology indices can silently fail to notify userspace.
- The rollback path for failed bytes writes depends on `old_ipc_control_data` and the current `scontrol->size`; mismatched sizes would make recovery unsafe.
- In the inspected source, there are duplicated lines and an extra opening brace near `sof_ipc4_bytes_put()`, which is a build risk if this subset is compiled as-is.

## Test/build signals
- Build coverage should include `sound/soc/sof` with IPC4 enabled to catch syntax, struct-size, and callback-table issues.
- Runtime signals include successful mixer/enum/bytes control reads and writes, no `Failed to find widget for kcontrol` logs, and correct userspace notifications after firmware control events.
- Negative tests should cover inactive widgets, invalid TLV sizes, bad ABI magic, oversized bytes payloads, and firmware set failures with rollback.
