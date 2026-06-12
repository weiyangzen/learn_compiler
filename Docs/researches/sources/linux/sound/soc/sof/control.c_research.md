# Research: sources/linux/sound/soc/sof/control.c

## Purpose
Provides ASoC control callbacks that dispatch mixer, switch, enum, and bytes controls to the active SOF IPC topology implementation.

## Important APIs/Data Structures
Defines `snd_sof_volume_get/put/info`, `snd_sof_switch_get/put`, `snd_sof_enum_get/put`, `snd_sof_bytes_get/put`, and extended bytes get/put variants. Uses `struct snd_sof_control`, `struct soc_mixer_control`, `struct soc_enum`, `struct soc_bytes_ext`, and `struct sof_ipc_tplg_ops`.

## Control Flow
Each callback unwraps topology private data to find `snd_sof_control`, gets `snd_sof_dev`, fetches IPC topology ops with `sof_ipc_get_ops(sdev, tplg)`, and calls the protocol-specific control function if present. Volatile extended get resumes the device and boots firmware before querying.

## Dependencies
Depends on ASoC control structures, SOF topology ops, runtime PM, and firmware boot helpers.

## Integration Points
Used by topology-created kcontrols across SOF IPC variants.

## Risks
If protocol callbacks are missing, many get paths return success with no data mutation and put paths often return false. Extended put only validates that TLV header size exists before dispatch.

## Test/Build Signals
Control behavior is validated by mixer visibility and successful IPC-specific get/put operations after topology load.
