# Research: sources/linux/sound/soc/sof/ops.h

## Purpose
Defines the central inline operation layer that dispatches SOF core actions to platform-specific `snd_sof_dsp_ops`.

## Important APIs/Data Structures
Key APIs include probe/remove/shutdown wrappers, DSP run/reset/core get/put, firmware run hooks, mailbox/register/block IO, IPC send, PCM platform callbacks, firmware loading, machine callbacks, chain DMA query, and `snd_sof_dsp_read_poll_timeout()`.

## Control Flow
Most functions check whether an optional platform op exists and either call it or return a neutral default. Mandatory ops are called directly. DSP core get/put maintains per-core refcounts and enabled core masks. Power-state changes are serialized with `power_state_access`.

## Dependencies
Depends on `struct snd_sof_dev`, `struct snd_sof_dsp_ops`, Linux IO accessors, PCM types, and SOF private definitions.

## Integration Points
Used throughout SOF core, IPC, PCM, PM, and platform drivers to avoid direct access to `sdev->pdata->desc->ops`.

## Risks
Inline defaults can hide missing optional behavior; mandatory ops must be validated during probe. Core refcount underflow is possible if callers put without matching get. Poll macro must not be used from atomic context when sleeping.

## Test/Build Signals
Compile coverage is broad because most SOF files include this header. Runtime validation includes platform probe, firmware boot, PCM callbacks, PM transitions, and register polling paths.
