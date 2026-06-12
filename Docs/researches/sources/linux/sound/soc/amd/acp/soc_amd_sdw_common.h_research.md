# Research: sources/linux/sound/soc/amd/acp/soc_amd_sdw_common.h

## Purpose
This header defines shared constants and prototypes for AMD ACP SoundWire machine drivers. It centralizes revision IDs, quirk bit fields, SoundWire link identifiers, CPU pin IDs, and the AMD machine context.

## Important APIs/Data Structures
Important constants include `ACP63_SDW_MAX_CPU_DAIS`, `ACP63_SDW_MAX_LINKS`, `AMD_SDW0`, `AMD_SDW1`, `ASOC_SDW_FOUR_SPK`, `ASOC_SDW_ACP_DMIC`, `ASOC_SDW_CODEC_SPKR`, ACP63 SW0/SW1 pin IDs, ACP70 pin IDs, and `ACP_DMIC_BE_ID`. `struct amd_mc_ctx` stores ACP revision and maximum SoundWire links. The header declares `get_acp63_cpu_pin_id()` and `get_acp70_cpu_pin_id()`.

## Control Flow
There is no runtime flow in the header. Machine drivers use the constants while parsing endpoints and call the declared helpers to map BE IDs to CPU pins.

## Dependencies
It includes Linux bit/type headers, ASoC core, and `sound/soc_sdw_utils.h` for SoundWire BE ID definitions.

## Integration Points
Both `acp-sdw-legacy-mach.c` and `acp-sdw-sof-mach.c` include this header. `acp-sdw-mach-common.c` implements its prototypes. ACP63/ACP70 ACPI match tables are expected to produce link/endpoint arrangements compatible with these constants.

## Risks
Pin constants are revision-specific; using ACP63 mappings for ACP70 or vice versa breaks DAI link creation. Quirk bit definitions share a single bitfield, so new quirks must avoid collisions with jack-source bits.

## Test/Build Signals
Build success confirms SoundWire utility dependencies are available. Runtime signals include valid CPU DAI names such as `SDW0 Pin0` and no invalid BE/link mapping errors.
