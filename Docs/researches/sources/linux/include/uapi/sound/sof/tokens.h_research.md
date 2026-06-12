# Research: sources/linux/include/uapi/sound/sof/tokens.h

## Purpose
This UAPI header defines SOF topology kcontrol IDs and numeric token IDs used to describe buffers, DAIs, schedulers, controls, components, and platform-specific audio interfaces.

## Important APIs/Data Structures
It provides kcontrol IDs for volume, enum, bytes, switch, volatile, and write-only controls. Token groups cover buffer, DAI, scheduler, volume/gain, SRC/ASRC, PCM, generic components, Intel SSP/DMIC/ALH/HDA/CAVS/copier, NXP i.MX SAI/ESAI/MICFIL, stream properties, mute LED, MediaTek AFE, AMD ACPDMIC/ACPI2S/ACP SDW, and mixer data.

## Control Flow
SOF topology loaders map token IDs to component fields and eventually send firmware IPC configuration for pipelines and controls.

## Dependencies
It is a standalone UAPI token file, but the numeric values must match topology configuration files and SOF parser code.

## Integration Points
It integrates with SOF topology tooling, ASoC topology parsers, control creation, and platform-specific DAI configuration.

## Risks
Token collisions exist by design for compatibility in some ranges, so consumers must interpret IDs within context. Renumbering any token breaks existing topology blobs.

## Test/Build Signals
Signals include successful SOF topology load, expected controls appearing in ALSA, and firmware accepting component and DAI configurations emitted from parsed tokens.
