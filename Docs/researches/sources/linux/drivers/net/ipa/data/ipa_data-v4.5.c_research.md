# Research: sources/linux/drivers/net/ipa/data/ipa_data-v4.5.c

## Purpose

This file defines the IPA v4.5 platform configuration exported as `ipa_data_v4_5`. It encodes the hardware-facing constants needed by the common IPA driver: QSB masters, AP and modem endpoint layout, GSI ring sizing, resource limits, memory map, and power votes.

## Important APIs/Data Structures

- `const struct ipa_data ipa_data_v4_5` selects `IPA_VERSION_4_5`, two QSB entries, eight modem route slots, seven endpoint entries, and the local resource/memory/power structures.
- `ipa_qsb_data[]` defines DDR and PCIe master parameters, including read-beat limits available in newer QSB data.
- `ipa_gsi_endpoint_data[]` maps AP command TX, AP LAN RX/TX, modem LAN RX/TX, modem command TX, and AP command RX. Its GSI channel data controls TRE count, event count, and TLV count used by transaction allocation.
- `ipa_resource_data` references five source resource types and two destination resource types.
- `ipa_mem_local_data[]` includes route/filter tables, modem and AP headers, process contexts, NAT and PDN config, quota/tethering/filter-route/drop stats, modem memory, and the microcontroller event ring.
- `ipa_power_data` uses a 100 MHz core clock and `memory`, `imem`, and `config` interconnects.

## Control Flow

No code executes directly in this file. Once selected by platform data, `ipa_data_v4_5` drives common initialization: GSI consumes endpoint/channel entries, IPA memory setup consumes the local memory table, resource setup programs source/destination resource limits, and power setup applies core clock and interconnect rates. The `version` field also selects the v4.5 GSI register table in `gsi_reg.c`.

## Dependencies

The file depends on shared IPA headers for endpoint names, endpoint configuration, memory ids, and `IPA_VERSION_4_5`. It uses `ARRAY_SIZE()` for all exported counts and `order_base_2()`-style ring sizing support through `<linux/log2.h>` expressions in endpoint channel initialization.

## Integration Points

`ipa_data_v4_5` is consumed by the IPA platform match flow and declared in `ipa_data.h`. Endpoint entries integrate with `gsi_channel_init()` and the IPA endpoint map. Memory offsets integrate with `ipa_cmd_table_init_add()`, `ipa_cmd_hdr_init_local_add()`, and DMA shared memory commands. Power data integrates with IPA clock/interconnect setup, and resource limits integrate with IPA resource register programming.

## Risks

This descriptor bridges older v4 behavior and later v4.5 register field layouts; a wrong version value would select incompatible GSI register encodings. QSB has two masters here, unlike v4.2/v4.7/v4.9/v4.11, so truncating the QSB array would lose PCIe configuration. Memory has multiple statistics and NAT regions with canary counts; overlapping offsets can cause subtle runtime corruption. GSI transaction capacity depends on ring size and TLV count consistency, and invalid values are rejected only at probe.

## Test/Build Signals

Build success confirms the static descriptor matches common IPA structures. Probe should show successful v4.5 register selection, endpoint validation, ring allocation, command-payload DMA pool setup for the command endpoint, IPA memory setup, and lookup of `memory`, `imem`, and `config` interconnects. Runtime signals include successful immediate command execution and route/filter initialization using eight modem route entries.
