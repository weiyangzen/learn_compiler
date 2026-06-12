# Research: sources/linux/drivers/net/ipa/ipa_data.h

## Purpose

This header defines the platform data contract used to describe IPA/GSI hardware variants. It documents and declares the structures that version-specific data files populate, including QSB settings, GSI channel data, IPA endpoint data, resource groups, memory layout, power/interconnect requirements, and the top-level `struct ipa_data`.

## Important APIs/Data Structures

- `IPA_RESOURCE_GROUP_MAX` caps source or destination resource groups at eight.
- `enum ipa_qsb_master_id` indexes DDR and PCIe QSB master entries.
- `struct ipa_qsb_data` describes outstanding write/read request limits and optional read-beat limits.
- `struct gsi_channel_data` stores TRE count, event count, and TLV FIFO depth for a GSI channel.
- `struct ipa_endpoint_data` stores filter support and IPA endpoint hardware config.
- `struct ipa_gsi_endpoint_data` binds EE id, GSI channel id, IPA endpoint id, direction, GSI channel data, and IPA endpoint data into one endpoint descriptor.
- `struct ipa_resource_limits`, `struct ipa_resource`, and `struct ipa_resource_data` describe source/destination resource limits by group.
- `struct ipa_mem_data` describes IPA-local memory regions plus deprecated fallback IMEM constants and SMEM size.
- `struct ipa_interconnect_data` and `struct ipa_power_data` describe bandwidth and core clock requirements.
- `struct ipa_data` aggregates all per-version data and is externally declared for IPA v3.1 through v5.5.

## Control Flow

The header has no executable flow. It establishes the data shape used by platform matching: once a compatible selects a `const struct ipa_data`, the IPA driver consumes the referenced arrays during init/config/setup. Endpoint data feeds both IPA endpoint setup and GSI channel setup; memory data feeds IPA local-memory mapping and command validation; resource and power data feed their respective hardware programming stages.

## Dependencies

It includes Linux types, `ipa_endpoint.h`, `ipa_mem.h`, and `ipa_version.h`. Version-specific data files and IPA runtime code must share these enum and structure definitions exactly, because the data arrays are indexed by endpoint names, memory ids, and local resource-type enums.

## Integration Points

All `sources/linux/drivers/net/ipa/data/ipa_data-v*.c` files instantiate the structures defined here. IPA main/platform code selects one exported `ipa_data_v*` symbol. `gsi_init()` consumes endpoint/channel descriptors. IPA memory, resource, table, command, and power modules consume the corresponding nested blocks. Device tree must match the selected descriptor's clocks, interconnect names, memory resources, and compatible string.

## Risks

This contract is broad and version-sensitive. Adding fields requires updating all version data files and all consumers. Counts must match array contents, and sparse endpoint arrays must preserve endpoint-name indexing. Deprecated IMEM fallback fields still support old systems, so removing or ignoring them can break legacy boards. Resource group maximums and channel/event ring requirements must stay consistent with hardware and validation code.

## Test/Build Signals

Compilation of every version-data file validates static initializer compatibility. Probe-time validation of endpoints, memory regions, resources, and interconnects is the practical test of each descriptor. Runtime signals include successful GSI channel allocation, IPA local-memory programming, route/filter table setup, power vote application, and modem route/filter operation for the selected `struct ipa_data`.
