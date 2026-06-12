# Research: sources/linux/drivers/net/ipa/data/ipa_data-v3.5.1.c

## Purpose

This file supplies the platform configuration descriptor for SoCs using IPA hardware version 3.5.1. It is a pure data source: it exports `ipa_data_v3_5_1`, which tells the IPA driver how to size and program QSB masters, AP and modem endpoints, GSI channel rings, resource groups, IPA-local memory, and power/interconnect votes for this hardware generation.

## Important APIs/Data Structures

- `const struct ipa_data ipa_data_v3_5_1` is the exported integration object consumed by the IPA platform match path.
- `ipa_qsb_data[]` defines two QSB masters, DDR and PCIe, with v3.5.1-style write/read limits and no `max_reads_beats` usage.
- `ipa_gsi_endpoint_data[]` defines seven endpoint slots, including AP command TX, AP LAN RX/TX, modem LAN RX/TX, modem command TX, and AP command RX. Each entry binds an IPA endpoint id to a GSI EE/channel id, direction, ring sizes, TLV depth, filter support, and endpoint config.
- `ipa_resource_src[]`, `ipa_resource_dst[]`, and `ipa_resource_data` describe five source resource types and two destination resource types across the v3.5.1 resource groups.
- `ipa_mem_local_data[]` defines the local SRAM map for microcontroller shared/info areas, IPv4/IPv6 filter and route tables, modem headers/proc context, AP proc context, modem memory, and the microcontroller event ring.
- `ipa_power_data` and `ipa_interconnect_data[]` provide a 75 MHz core clock plus `memory`, `imem`, and `config` interconnect votes.

## Control Flow

There is no executable control flow in this file. At probe time, a device-tree compatible selects this descriptor, and higher-level IPA initialization walks the arrays referenced by `ipa_data_v3_5_1`. The data then drives endpoint creation, GSI channel/event ring allocation, resource programming, IPA memory layout validation, table initialization, and power vote setup. For this older version the final descriptor also sets `backward_compat` bits such as command queue, suspend interrupt, HOLB drop interrupt, and dual-TX compatibility workarounds.

## Dependencies

The file depends on `ipa_data.h` for the aggregate data contracts, `ipa_endpoint.h` for endpoint names and endpoint configuration fields, `ipa_mem.h` for IPA memory region ids, and `ipa_version.h` for `IPA_VERSION_3_5_1`. Kernel helpers from `<linux/array_size.h>` and `<linux/log2.h>` are used for `ARRAY_SIZE()` and order calculations in ring sizing expressions.

## Integration Points

The exported descriptor feeds the IPA main/platform layer and indirectly the GSI setup path through each `struct ipa_gsi_endpoint_data`. Memory entries integrate with the table, command, header, and microcontroller code because offsets in this file become IPA-local addresses used by immediate commands. Resource groups integrate with IPA resource programming, while interconnect names must match the corresponding device-tree interconnect name entries.

## Risks

Endpoint ids, GSI channel ids, and EE ids must match firmware and device-tree expectations; mismatches would bind traffic to the wrong hardware path. Ring sizes and TLV counts must remain powers of two and large enough for command transactions. Memory offsets include canary slots and adjacent regions, so size or offset drift can corrupt route/filter tables or modem-owned memory. The deprecated IMEM address/size values remain present for old systems, so stale constants can break legacy device trees.

## Test/Build Signals

Build coverage comes from compiling this data object with the IPA driver and resolving `ipa_data_v3_5_1` from `ipa_data.h`. Probe-time validation should exercise endpoint data checks in GSI initialization, IPA memory layout checks, command table/header validation, and interconnect lookup for `memory`, `imem`, and `config`. Runtime signals include successful command endpoint setup, modem route table initialization with `modem_route_count = 8`, and absence of GSI channel allocation or IPA memory-region errors during boot.
