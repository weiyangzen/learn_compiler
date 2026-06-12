# Research: sources/linux/drivers/net/ipa/data/ipa_data-v4.7.c

## Purpose

This file exports `ipa_data_v4_7`, the hardware configuration descriptor for IPA version 4.7 platforms. It keeps SoC-specific endpoint, resource, memory, QSB, and power values out of the generic IPA/GSI runtime code.

## Important APIs/Data Structures

- `const struct ipa_data ipa_data_v4_7` selects `IPA_VERSION_4_7`, one QSB entry, eight modem route slots, seven endpoint entries, and v4.7 resource, memory, and power descriptors.
- `ipa_qsb_data[]` contains the DDR master configuration for this generation.
- `ipa_gsi_endpoint_data[]` defines the AP command channel, AP LAN RX/TX channels, modem LAN RX/TX channels, modem command TX, and AP command RX. It preserves the common 256/512 TRE and event sizing pattern used by nearby v4 versions.
- `ipa_resource_src[]` and `ipa_resource_dst[]` define five source and two destination resource types.
- `ipa_mem_local_data[]` includes table memory, headers, proc contexts, NAT/PDN config, modem/AP quota stats, tethering/drop stats, modem memory, and an end marker.
- `ipa_power_data` sets a 100 MHz core clock with `memory`, `imem`, and `config` interconnect entries.

## Control Flow

The file is static data only. After platform selection, common IPA code traverses the descriptor to initialize memory and resources, while GSI code initializes channels and event rings from the endpoint array. `gsi_reg.c` maps `IPA_VERSION_4_7` to the v4.5 GSI register layout, so this data shares the v4.5 register encoding while keeping v4.7-specific tables and bandwidths.

## Dependencies

It depends on `ipa_data.h`, `ipa_endpoint.h`, `ipa_mem.h`, and `ipa_version.h`, plus kernel array/log2 helpers. The values are meaningful only with the endpoint, memory, and version enums defined in those headers and with downstream runtime validation in `gsi.c` and IPA memory/resource setup.

## Integration Points

The exported descriptor is referenced from the platform match table through `ipa_data.h`. Endpoint data integrates with both IPA endpoint maps and GSI channel setup. Local memory entries integrate with route/filter/header initialization and statistics regions. Interconnect names must match device-tree `interconnect-names`; the version value integrates with register selection in `gsi_reg.c` and corresponding IPA register logic.

## Risks

Because v4.7 uses the v4.5 GSI register table, changing only data while expecting new register semantics would be wrong. The local memory map is dense and has explicit canary counts; errors can break table initialization or corrupt modem/statistics regions. Endpoint entries are sparse by endpoint name and must align with `IPA_ENDPOINT_*` indexes. Removing the `imem` interconnect would break systems whose device trees still expose it for this version.

## Test/Build Signals

Build signal is successful compilation and symbol linkage for `ipa_data_v4_7`. Probe-time signals include GSI register-table selection, endpoint channel validation, DMA ring allocation, memory-region parsing, and interconnect lookup for all three names. Runtime sanity checks include successful AP command TX operation, initialized route/filter tables for eight modem routes, and no IPA memory overlap or GSI event-ring setup errors.
