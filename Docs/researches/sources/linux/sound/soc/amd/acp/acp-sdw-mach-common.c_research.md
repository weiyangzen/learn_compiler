# Research: sources/linux/sound/soc/amd/acp/acp-sdw-mach-common.c

## Purpose
This file provides common AMD ACP SoundWire machine helpers for mapping SoundWire backend DAI IDs to ACP CPU pin IDs. Both legacy and SOF SoundWire machine drivers use it.

## Important APIs/Data Structures
The exported functions are `get_acp63_cpu_pin_id()` and `get_acp70_cpu_pin_id()`, both in namespace `SND_SOC_AMD_SDW_MACH`. Inputs are SoundWire link ID, backend DAI ID, output CPU pin pointer, and device for diagnostics. Constants are defined in `soc_amd_sdw_common.h`.

## Control Flow
For ACP63, link 0 maps jack, amp, and DMIC BE IDs across SW0 audio TX/RX pins, while link 1 collapses jack/amp output to SW1 audio0 TX and jack/amp/DMIC input to SW1 audio0 RX. For ACP70/71/72, links 0 and 1 share the same audio0/audio1/audio2 TX/RX pin mapping. Unsupported BE IDs or link IDs return `-EINVAL` and log errors where appropriate.

## Dependencies
It depends on Linux device logging, module support, and `soc_amd_sdw_common.h`, which supplies BE ID constants from SoundWire utilities and ACP pin constants.

## Integration Points
`acp-sdw-legacy-mach.c` and `acp-sdw-sof-mach.c` call these helpers while creating DAI links from parsed SoundWire endpoints. ACPI match tables indirectly depend on these mappings because their endpoint arrangements must resolve to valid CPU pins.

## Risks
Any mismatch between SoundWire endpoint BE IDs and these pin maps produces invalid DAI names or failed card registration. ACP63 and ACP70 have different pin numbering, so adding a new revision requires explicit mapping rather than assuming compatibility.

## Test/Build Signals
Build success requires SoundWire BE ID constants to be available. Runtime signals include debug logs with expected link/BE/pin triples on ACP70 and absence of `Invalid be id` or `Invalid link id` errors during SoundWire card registration.
