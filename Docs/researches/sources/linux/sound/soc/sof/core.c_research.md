# Research: sources/linux/sound/soc/sof/core.c

## Purpose
Implements the SOF core device lifecycle, firmware boot state tracking, module parameter overrides, machine selection, IPC/path selection, probe continuation, remove, shutdown, and machine platform-device registration.

## Important APIs/Data Structures
Exports `sof_debug_check_flag()`, `sof_print_oops_and_stack()`, `sof_set_fw_state()`, `snd_sof_device_probe()`, `snd_sof_device_probe_completed()`, `snd_sof_device_remove()`, `snd_sof_device_shutdown()`, `sof_machine_register()`, and `sof_machine_unregister()`. Uses `struct snd_sof_dev`, `struct snd_sof_pdata`, and `struct sof_loadable_file_profile`.

## Control Flow
Probe allocates `snd_sof_dev`, applies module overrides, initializes ops, lists, locks, and timeouts, runs early probe, then either schedules work or continues synchronously. Continue validates environment, selects machine and files, initializes debugfs/IPC, loads and runs firmware, optionally starts trace, registers component DAIs, machine driver, and clients. Remove unwinds clients, machine, trace, IPC, debug, hardware, ops, and firmware.

## Dependencies
Depends on firmware APIs, PM runtime, SOF ops, SOF PCI/OF support, ASoC machine registration, debug/trace/client subsystems, and tracepoints.

## Integration Points
Called by bus-specific SOF drivers such as PCI and OF wrappers.

## Risks
Probe has many staged resources and must preserve unwind order. IPC fallback can force ops reinitialization after machine selection.

## Test/Build Signals
Successful probe reaches `SOF_FW_BOOT_COMPLETE`, component registration, machine registration, and client registration.
