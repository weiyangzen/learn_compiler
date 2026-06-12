# Research: sources/linux/include/uapi/sound/skl-tplg-interface.h

## Purpose
This UAPI header defines Intel Skylake DSP topology private-data types shared between ALSA topology blobs and the kernel parser.

## Important APIs/Data Structures
It defines control type IDs, queue limits, UUID string size, and enums for event type, channel configuration, module type, core affinity, pipe connection, hardware connection, device type, interleaving, sample type, pin type, module parameter type, token direction, and tuple/data block type. `skl_dfw_algo_data` carries packed algorithm parameter payloads.

## Control Flow
During topology load, the driver interprets token tuples using these enums and populates module, pipe, pin, format, and algorithm configuration before firmware setup.

## Dependencies
The header depends on `<linux/types.h>` for UAPI integer types and uses `__packed` for the flexible algorithm data structure.

## Integration Points
It integrates with `snd_sst_tokens.h`, ASoC topology files, Intel DSP firmware private-data blocks, and Skylake/Kaby Lake audio machine drivers.

## Risks
Enum values are ABI-visible in topology blobs. The typo-compatible token ecosystem and packed flexible data require strict parser bounds checks.

## Test/Build Signals
Signals include successful ASoC topology parsing, DSP pipeline creation, and no parser warnings for supported channel/format/module combinations.
