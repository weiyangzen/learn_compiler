# Research: sources/linux/drivers/net/ipa/data/ipa_data-v5.0.c

## Purpose

This file defines the IPA v5.0 configuration exported as `ipa_data_v5_0`. It captures v5.0-specific endpoint wiring, QSB master configuration, resource groups, local memory layout, modem route table sizing, and power/interconnect rates for the generic IPA driver.

## Important APIs/Data Structures

- `const struct ipa_data ipa_data_v5_0` selects `IPA_VERSION_5_0`, two QSB entries, eleven modem route entries, seven endpoint entries, and v5.0 resource/memory/power descriptors.
- `ipa_qsb_data[]` describes DDR and PCIe QSB masters.
- `ipa_gsi_endpoint_data[]` defines AP command TX, AP LAN RX/TX, modem LAN RX/TX, modem command TX, and AP command RX, with v5-compatible endpoint ids and GSI channel ring sizes.
- The resource arrays keep five source types but expand destination resources to three classes, reflecting the v5 resource model.
- `ipa_mem_local_data[]` includes a leading microcontroller event ring, UC shared/info, filter/route tables, modem/AP headers, proc contexts, quota stats, AP filter space, filter-route/drop stats, modem memory, NAT table, and PDN config.
- `ipa_power_data` uses a 200 MHz core clock and the `memory` and `config` interconnects.

## Control Flow

This file has no functions. Once selected by platform data, its descriptor drives common IPA setup. Downstream, `IPA_VERSION_5_0` selects v5.0 GSI register descriptions and v5 command encodings, including wider endpoint fields in immediate commands. Endpoint data controls ring allocation and GSI transaction limits, while memory data controls IPA-local address programming.

## Dependencies

The file depends on shared IPA data, endpoint, memory, and version headers. It also depends on v5.0-aware runtime code in `gsi_reg.c`, `gsi.c`, and `ipa_cmd.c`, because v5.0 changes event-count register discovery, endpoint field widths, and some resource/register layouts.

## Integration Points

The exported `ipa_data_v5_0` symbol is selected by the platform match path. The endpoint array feeds IPA endpoint setup and GSI channel initialization. The v5 resource arrays feed IPA resource programming. Memory offsets are consumed by table, header, stats, NAT, and command code. Power data integrates with IPA clock and interconnect setup, and the eleven modem route count feeds route table allocation.

## Risks

v5.0 introduces a three-entry destination resource table and larger modem route count; reusing older v4 assumptions would under-size routing or resource programming. Immediate-command endpoint encoding changes at v5.0, so the version value must stay correct. The local memory map is larger and starts with `IPA_MEM_UC_EVENT_RING`; moving this can affect microcontroller readiness. QSB has two masters, so boards expecting PCIe-related configuration need both entries.

## Test/Build Signals

Compilation validates the descriptor shape and `ipa_data_v5_0` linkage. Probe should select v5.0 GSI registers, read v5.0 event-ring counts through `HW_PARAM_4`, validate seven endpoint entries, allocate command payload pools, and program three destination resource classes. Runtime signals include successful command TX, route/filter initialization for eleven modem routes, and stable modem/AP endpoint traffic.
