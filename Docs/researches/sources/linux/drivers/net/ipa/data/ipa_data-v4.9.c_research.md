# Research: sources/linux/drivers/net/ipa/data/ipa_data-v4.9.c

## Purpose

This file supplies the IPA version 4.9 platform descriptor exported as `ipa_data_v4_9`. It defines the v4.9 endpoint/channel topology, local resource budgets, IPA memory map, QSB settings, and power/interconnect requirements for the shared IPA driver.

## Important APIs/Data Structures

- `const struct ipa_data ipa_data_v4_9` selects `IPA_VERSION_4_9`, one QSB entry, eight modem route entries, seven endpoints, and the local data blocks.
- `ipa_qsb_data[]` contains DDR QSB configuration.
- `ipa_gsi_endpoint_data[]` maps AP command, AP LAN, modem LAN, modem command, and AP command RX endpoints to GSI channels and event rings.
- Local `ipa_resource_src[]` and `ipa_resource_dst[]` arrays define five source and two destination resource classes.
- `ipa_mem_local_data[]` includes microcontroller shared/info/event-ring regions, route/filter tables, modem/AP headers, proc contexts, NAT table, quota/tethering/filter-route/drop stats, modem memory, and PDN config.
- `ipa_power_data` specifies a 150 MHz core clock and two interconnects, `memory` and `config`.

## Control Flow

The descriptor is selected before hardware setup and then consumed by common initialization code. GSI channel init validates ring sizes and TLV depth, allocates event rings and TRE rings, and creates command payload pools from the endpoint data. IPA memory and resource setup use the memory/resource arrays to program hardware. The `version` field selects the v4.9 GSI register description, which differs from the v4.5/v4.7 and v4.11 tables.

## Dependencies

The file includes shared IPA data, endpoint, memory, and version headers and uses kernel array/log2 helpers. Correct operation depends on endpoint and memory enum definitions matching the array indexing used here. It also depends on GSI register descriptions existing for `IPA_VERSION_4_9`.

## Integration Points

`ipa_data_v4_9` is declared in `ipa_data.h` and selected by device-tree compatible data. Endpoint entries feed IPA endpoint setup and GSI channel initialization. Memory offsets feed table/header immediate commands and DMA shared-memory operations. Interconnect names integrate with IPA power setup, and `modem_route_count = 8` integrates with route table sizing.

## Risks

The v4.9 layout drops the `imem` interconnect compared with several older v4 descriptors, so using the wrong descriptor for a board can make power setup mismatch device-tree names. The memory map includes many stats and NAT regions with canary counts, so manual changes need overlap and size checks. `IPA_VERSION_4_9` selects a distinct GSI register table; incorrect versioning can misprogram QoS, doorbell, or interrupt fields. Endpoint direction errors would break TX/RX DMA semantics and transaction completion handling.

## Test/Build Signals

Build success verifies the descriptor and exported symbol. Probe should validate seven endpoint entries, select v4.9 GSI registers, allocate command/data rings, program memory/resource tables, and acquire `memory` and `config` interconnects. Runtime signals include successful immediate-command transactions, route/filter initialization for eight modem routes, and stable TX/RX completion events on the configured AP channels.
