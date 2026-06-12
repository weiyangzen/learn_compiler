# Research: sources/linux/sound/soc/sof/loader.c

## Purpose
Provides generic SOF firmware loading and boot sequencing helpers shared by platform DSP drivers.

## Important APIs/Data Structures
Exports `snd_sof_load_firmware_raw()`, `snd_sof_load_firmware_memcpy()`, `snd_sof_run_firmware()`, and `snd_sof_fw_unload()`. Uses `struct snd_sof_dev`, `struct snd_sof_pdata`, `sdev->basefw`, IPC-specific firmware loader ops, and boot wait state in `sdev`.

## Control Flow
Raw loading builds a firmware path from platform prefixes, requests firmware, and asks IPC loader ops to parse/drop extended manifests. Memcpy loading validates the firmware, resets the DSP, and delegates block loading to `load_fw_to_dsp`. Running firmware creates boot debugfs on first boot, calls pre-run platform ops, starts the DSP, waits for `sdev->boot_wait`, updates firmware state, then runs post-run and IPC post-boot hooks.

## Dependencies
Depends on Linux firmware loading, SOF debugfs, platform `snd_sof_dsp_ops`, IPC firmware loader callbacks, and boot-state transitions.

## Integration Points
Platform ops such as MediaTek `load_firmware = snd_sof_load_firmware_memcpy` use this file. IPC implementations provide `parse_ext_manifest`, `validate`, `load_fw_to_dsp`, and `post_fw_boot`.

## Risks
Firmware path construction and extended manifest parsing must match firmware packaging. Boot wait relies on interrupt-side FW_READY processing. Error paths release `basefw.fw`; callers must not reuse stale firmware pointers.

## Test/Build Signals
Build is tied to core SOF. Runtime signals are firmware request success, invalid header failures, DSP reset errors, boot timeout diagnostics, `fw_version` debugfs creation, and successful transition to `SOF_FW_BOOT_COMPLETE`.
