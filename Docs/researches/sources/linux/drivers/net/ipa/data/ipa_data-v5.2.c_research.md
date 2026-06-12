# Research: sources/linux/drivers/net/ipa/data/ipa_data-v5.2.c

## Purpose

This file exports `ipa_data_v5_2`, the static IPA/GSI configuration for IPA version 5.2 SoCs. It provides the version-specific data needed by common IPA code to initialize endpoints, resources, local memory, QSB, modem routing capacity, and power management.

## Important APIs/Data Structures

- `const struct ipa_data ipa_data_v5_2` selects `IPA_VERSION_5_2`, one QSB entry, eleven modem route entries, seven endpoint entries, and v5.2 data blocks.
- `ipa_qsb_data[]` contains the DDR QSB configuration.
- `ipa_gsi_endpoint_data[]` maps AP command/data and modem command/data endpoints to GSI channels and endpoint ids, with TRE/event/TLV sizing used by GSI transaction setup.
- `ipa_resource_src[]` defines five source resource classes; `ipa_resource_dst[]` defines three destination classes, matching the v5 resource shape.
- `ipa_mem_local_data[]` includes UC shared/info, filter/route tables, modem/AP headers, process contexts, quota and tethering stats, filter-route/drop stats, modem memory, NAT table, and PDN config.
- `ipa_power_data` sets a 200 MHz core clock and includes `memory` and `config` interconnects.

## Control Flow

There is no local executable code. Platform data selection hands `ipa_data_v5_2` to the common IPA driver, which then initializes GSI channels, event rings, IPA endpoints, memory regions, resource groups, and power votes. The version field maps to the v5.0 GSI register set in `gsi_reg.c`, so this descriptor uses the v5 register family while maintaining its own v5.2 memory/resource constants.

## Dependencies

The file uses common IPA headers for data structures and enums and kernel helpers for array sizing. Runtime correctness depends on `gsi.c` accepting the channel data, `gsi_reg.c` mapping v5.2 to v5.0 register descriptions, and `ipa_cmd.c` using v5 endpoint encoding rules for immediate commands.

## Integration Points

`ipa_data_v5_2` is declared in `ipa_data.h` and selected by device-tree compatible data. Its endpoints drive both IPA endpoint maps and GSI channel creation. Its memory table integrates with IPA table/header/statistics/NAT programming. Its three destination resources integrate with v5 resource programming. Power data must match device-tree clock and interconnect names.

## Risks

The v5.2 table omits deprecated `imem_addr` and `imem_size` assignments present in some other descriptors; older board descriptions that expect fallback IMEM constants would not get them here. v5.2 still uses the v5.0 GSI register table, so any future v5.2-only register differences would need explicit code support. The route count of eleven must stay synchronized with memory sizing. Endpoint ids now use v5-wide immediate command fields, making accidental downgrade to older version semantics dangerous.

## Test/Build Signals

Build success verifies symbol linkage and static initializer compatibility. Probe should validate seven endpoints, select v5.0-family GSI registers for IPA v5.2, allocate rings/pools, program five source and three destination resource types, and acquire `memory` and `config` interconnects. Runtime signals include command pipeline clear success and route/filter table initialization for eleven modem routes.
