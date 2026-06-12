# Research: sources/linux/drivers/net/ipa/data/ipa_data-v3.1.c

## Purpose
Static SoC configuration data for Qualcomm IPA hardware version 3.1. It describes endpoints, resource groups, resource limits, IPA-local memory layout, interconnect bandwidths, power data, QSB settings, and the exported `ipa_data_v3_1` descriptor consumed by the IPA driver.

## Important APIs/Data Structures
- `enum ipa_resource_type` and `enum ipa_rsrc_group_id` define IPA v3.1 source/destination resource indices and groups.
- `ipa_qsb_data` defines QSB master read/write limits.
- `ipa_gsi_endpoint_data` maps AP and modem logical endpoints to GSI execution environments, channel IDs, endpoint IDs, transfer ring sizes, DMA mode, checksums, QMAP, aggregation, and status endpoint behavior.
- `ipa_resource_src`, `ipa_resource_dst`, and `ipa_resource_data` describe source/destination resource limits.
- `ipa_mem_local_data` and `ipa_mem_data` define IPA-resident memory regions and IMEM/SMEM sizing.
- `ipa_power_data` and `ipa_interconnect_data` define clock and bandwidth requirements.
- `ipa_data_v3_1` is the exported version descriptor.

## Control Flow
This file has no runtime control flow. Its initializer tables are compiled into the IPA driver and selected by version-matching logic elsewhere. At runtime, core IPA code reads the exported descriptor to configure endpoints, resources, memory, power, and hardware quirks for IPA v3.1.

## Dependencies
- Internal IPA headers: `ipa_data.h`, `ipa_endpoint.h`, `ipa_mem.h`, and `ipa_version.h`.
- Kernel helpers: `ARRAY_SIZE`, `BIT`, and `ilog2`.
- Assumes enum values for endpoint IDs, GSI execution environments, memory IDs, route/filter memory IDs, sequence types, and backward-compatibility bits match the included headers.

## Integration Points
- Built by the IPA Makefile through `IPA_DATA_VERSIONS`.
- The exported `ipa_data_v3_1` descriptor is the integration contract for IPA version selection.
- Endpoint entries define AP command, AP LAN RX, AP modem TX/RX, and modem-side endpoints used by the IPA endpoint and GSI setup code.

## Risks
- These tables encode hardware-specific constants; incorrect channel IDs, endpoint IDs, resource limits, or memory offsets can cause probe failures or data-path corruption.
- Sparse endpoint entries mean consumers must respect `endpoint_count` and handle missing endpoints correctly.
- Memory regions use canary counts and fixed offsets; overlap or size errors would likely surface only during hardware initialization.
- Power/interconnect units are documented in comments and must remain consistent with IPA power code expectations.

## Test/Build Signals
- Build `ipa_data-v3.1.o` as part of `CONFIG_QCOM_IPA`.
- Runtime signals include successful IPA v3.1 probe, endpoint/resource validation, memory initialization without canary or overlap complaints, interconnect voting, command endpoint operation, and AP-modem traffic over QMAP/checksum-enabled endpoints.
