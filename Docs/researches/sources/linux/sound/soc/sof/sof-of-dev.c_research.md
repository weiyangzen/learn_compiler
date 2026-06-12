# Research: sources/linux/sound/soc/sof/sof-of-dev.c

## Purpose
This file provides the generic Open Firmware/Device Tree platform wrapper for SOF DSP devices. It converts OF match data into `snd_sof_pdata` and delegates hardware bring-up to the SOF core.

## Important APIs/Data Structures
It exports `sof_of_pm`, `sof_of_probe`, `sof_of_remove`, and `sof_of_shutdown`. Probe allocates `struct snd_sof_pdata`, reads a `struct sof_dev_desc` through `device_get_match_data`, and fills the base IPC firmware/topology file profile. Deprecated module parameters still populate path/name overrides.

## Control Flow
Probe validates match data and descriptor ops, stores descriptor and device pointers, applies optional module-parameter path overrides, sets `sof_of_probe_complete`, and calls `snd_sof_device_probe`. The completion callback enables runtime PM with SOF autosuspend delay. Remove disables runtime PM and calls `snd_sof_device_remove`; shutdown calls `snd_sof_device_shutdown`.

## Dependencies
It depends on OF match data supplied by platform-specific SOF drivers, SOF core probe/remove helpers, runtime PM, and firmware/topology profile fields from `sound/sof.h`.

## Integration Points
Platform drivers for DT-described DSPs can use this wrapper as their probe/remove/shutdown implementation and share `sof_of_pm`.

## Risks
Missing descriptor ops fail probe. The path module parameters are deprecated, so new integrations should prefer central SOF module configuration. Runtime PM only becomes active after successful core probe completion.

## Test/Build Signals
Build signal is exported symbol use by OF platform SOF drivers. Runtime test requires a DT-compatible SOF descriptor, successful firmware/topology loading, and autosuspend after probe completion.
