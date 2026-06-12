# Research: sources/linux/drivers/net/ipa/data/ipa_data-v5.5.c

## Purpose

This file defines `ipa_data_v5_5`, the platform configuration for IPA version 5.5. It is the newest version-data file in this group and supplies the common IPA driver with v5.5 endpoint topology, QSB settings, resource limits, local memory layout, modem route capacity, and power/interconnect rates.

## Important APIs/Data Structures

- `const struct ipa_data ipa_data_v5_5` selects `IPA_VERSION_5_5`, two QSB entries, eleven modem route entries, seven endpoint entries, and v5.5 resource/memory/power descriptors.
- `ipa_qsb_data[]` defines DDR and PCIe QSB masters.
- `ipa_gsi_endpoint_data[]` configures AP command TX, AP LAN RX/TX, modem LAN RX/TX, modem command TX, and AP command RX. The AP LAN RX channel uses larger 512 TRE/event rings, while other local channels use 256-entry rings.
- Resource data keeps five source types and three destination types, matching the v5 resource model.
- `ipa_mem_local_data[]` includes UC event/shared/info regions, filter/route table regions, modem/AP headers, process contexts, quota/tethering/filter-route/drop stats, AP filter regions, modem memory, NAT table, and PDN config.
- `ipa_power_data` uses a 200 MHz core clock and two interconnects, `memory` and `config`.

## Control Flow

The file has no functions. `ipa_data_v5_5` is selected by platform matching and then consumed by common IPA/GSI initialization. The version value maps to the v5.0 GSI register table in `gsi_reg.c`, while the memory/resource arrays provide v5.5-specific hardware layout. Endpoint data is validated and then used to allocate GSI event rings, TRE rings, and transaction pools.

## Dependencies

It depends on the common IPA data, endpoint, memory, and version headers plus kernel array/log2 helpers. Runtime support depends on v5-capable GSI register and command logic, especially v5 event count discovery and full-byte endpoint ids in packet-init immediate commands.

## Integration Points

The descriptor is declared in `ipa_data.h` and selected from the platform match table. Endpoint data integrates with IPA endpoint maps, GSI channel setup, and command endpoint pool initialization. Memory offsets integrate with IPA command/table/header/statistics/NAT handling. Resource descriptors integrate with resource programming, and interconnect names integrate with IPA power setup.

## Risks

The v5.5 descriptor has two QSB masters and a large SMEM reservation, so truncating either can break PCIe/QSB behavior or modem shared memory usage. It uses v5-style three destination resources and eleven modem routes; old v4 assumptions would under-program hardware. Memory offsets are dense and include several stats regions with canaries, creating overlap risk. Because v5.5 maps to the v5.0 GSI register descriptions, future hardware-specific register changes would need code updates, not just data edits.

## Test/Build Signals

Build success validates the exported descriptor. Probe-time signals include v5.0-family GSI register selection for IPA v5.5, endpoint validation for seven entries, QSB programming for DDR and PCIe, five source/three destination resource programming, and interconnect lookup for `memory` and `config`. Runtime evidence includes successful immediate commands, pipeline clear completion, and route/filter table operation for eleven modem routes.
