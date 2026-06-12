# Research: sources/linux/drivers/net/ipa/data/ipa_data-v4.2.c

## Purpose

This file provides the static platform data for IPA version 4.2. It exports `ipa_data_v4_2`, which lets the generic IPA driver configure the hardware without hard-coding per-SoC endpoint ids, GSI channel sizes, resource groups, local SRAM regions, and power/interconnect parameters.

## Important APIs/Data Structures

- `const struct ipa_data ipa_data_v4_2` names `IPA_VERSION_4_2`, declares one QSB entry, eight modem route slots, eight endpoint entries, and points at resource, memory, and power descriptors.
- `ipa_gsi_endpoint_data[]` is larger than most later v4 tables in this group, with eight entries for AP command/data endpoints and modem command/data endpoints.
- `ipa_resource_src[]` and `ipa_resource_dst[]` cover five source and two destination resource types, with v4.2 resource group counts defined by local enum constants.
- `ipa_mem_local_data[]` describes microcontroller areas, filter/route table space, modem header/proc context, AP proc context, PDN config, quota/tethering stats, modem memory, and an end marker.
- `ipa_power_data` sets a 100 MHz core clock and uses `memory`, `imem`, and `config` interconnects.

## Control Flow

This file is table-only. During probe, the v4.2 compatible selects `ipa_data_v4_2`; IPA and GSI initialization then iterate the arrays by the counts embedded in the descriptor. A notable downstream behavior is that `gsi.c` treats `IPA_VERSION_4_2` specially by allocating modem channels through generic GSI commands, so the modem endpoint entries in this data influence both local AP channel setup and the modem-channel allocation workaround.

## Dependencies

The file includes `ipa_data.h`, `ipa_endpoint.h`, `ipa_mem.h`, and `ipa_version.h`. It relies on shared endpoint names and memory ids being stable, and uses kernel `ARRAY_SIZE()` to derive table counts. The GSI runtime code depends on the endpoint channel data satisfying its constraints for power-of-two ring sizes, event counts, and TLV depth.

## Integration Points

Endpoint descriptors feed `gsi_init()` and IPA endpoint setup, establishing the endpoint-id to GSI EE/channel mapping. Resource descriptors feed IPA resource programming. Memory descriptors are consumed by memory initialization, route/filter table setup, and immediate commands. The final `version` field selects v4.0-era GSI register descriptions in `gsi_reg.c`, while still driving v4.2-specific generic flow-control behavior in `gsi.c`.

## Risks

The v4.2 path has a modem-channel allocation workaround, so incorrect modem endpoint/channel entries can fail setup or leave modem channels unallocated. Endpoint count and endpoint-name indexing must line up with `IPA_ENDPOINT_*` values; sparse or misordered entries can silently change command/data channel selection. Local memory contains an end marker and smaller SMEM size than later versions, so table growth can exceed this layout. Interconnect names include `imem`, which must exist in older device-tree descriptions.

## Test/Build Signals

Build validation is basic C compilation plus external symbol resolution for `ipa_data_v4_2`. Probe-time signals should include successful GSI validation of eight endpoints, modem generic channel allocation on v4.2, IPA memory-region validation, and acquisition of `memory`, `imem`, and `config` interconnects. Runtime signals include command endpoint immediate-command success and route/filter table initialization within the v4.2 local memory map.
