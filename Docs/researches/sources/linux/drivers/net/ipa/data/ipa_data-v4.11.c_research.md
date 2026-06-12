# Research: sources/linux/drivers/net/ipa/data/ipa_data-v4.11.c

## Purpose

This file defines the boot-time IPA/GSI configuration for SoCs with IPA version 4.11. It exports `ipa_data_v4_11`, a static descriptor that parameterizes common IPA code with v4.11 endpoint wiring, resource limits, local memory regions, QSB configuration, and power/interconnect rates.

## Important APIs/Data Structures

- `const struct ipa_data ipa_data_v4_11` selects `IPA_VERSION_4_11`, one QSB master, eight modem route entries, seven endpoint descriptors, and the local resource, memory, and power blocks.
- `ipa_qsb_data[]` contains only the DDR master for this generation.
- `ipa_gsi_endpoint_data[]` maps AP command TX, AP LAN RX/TX, modem LAN RX/TX, modem command TX, and AP command RX to GSI channel and endpoint ids. Ring sizes are mostly 256 events/TREs, with AP LAN RX using 512.
- The local `enum ipa_resource_type` plus `ipa_resource_src[]` and `ipa_resource_dst[]` define five source and two destination resource classes and their per-group min/max limits.
- `ipa_mem_local_data[]` covers the microcontroller shared/info regions, hashed and non-hashed IPv4/IPv6 filter/route tables, modem and AP headers, proc contexts, NAT/PDN/config and stats regions, modem memory, and an end marker.
- `ipa_power_data` uses a 150 MHz core clock and two interconnects: `memory` and `config`.

## Control Flow

The file has no functions. Its data is reached when the platform match table chooses the v4.11 descriptor, after which IPA initialization consumes each referenced table. Endpoint and channel descriptors are validated before GSI rings are allocated; memory descriptors are used to program IPA-local table and header addresses; resource arrays are pushed into resource programming; and the power block is used by IPA power setup.

## Dependencies

The descriptor uses definitions from `ipa_data.h`, endpoint identifiers and config enums from `ipa_endpoint.h`, memory ids from `ipa_mem.h`, and version constants from `ipa_version.h`. `ARRAY_SIZE()` ties descriptor counts to local arrays, reducing manual count drift.

## Integration Points

`ipa_data_v4_11` is an external symbol declared in `ipa_data.h` and selected by IPA platform data. The endpoint array feeds both IPA endpoint setup and `gsi_init()`. Memory offsets integrate with `ipa_cmd.c`, `ipa_mem.c`, and table/header initialization because immediate commands encode these offsets. Interconnect names must match device-tree entries, and the version value selects v4.11-specific register descriptions in the GSI and IPA register layers.

## Risks

The v4.11 register and command encoding differs from earlier v4.x and v5.x paths; using this descriptor with the wrong compatible would select the wrong register map and memory layout. The endpoint array includes modem endpoints that the AP may not initialize as local channels, so EE ids must be accurate. The local memory table includes several statistics and NAT/PDN regions, making offset mistakes likely to overlap runtime-managed data. Dropping the `config` interconnect or under-voting bandwidth can make register or memory programming unreliable under load.

## Test/Build Signals

Compilation should prove the exported symbol and static initializers match the shared data structures. Probe logs should show successful selection of IPA v4.11 register sets, GSI channel data validation, local memory setup with `ARRAY_SIZE(ipa_mem_local_data)`, and interconnect acquisition for `memory` and `config`. Functional signals include command TX setup, route/filter table initialization, and modem route table capacity of eight entries.
