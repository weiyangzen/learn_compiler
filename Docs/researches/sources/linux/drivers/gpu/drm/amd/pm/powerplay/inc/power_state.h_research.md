# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/power_state.h

## Purpose

`power_state.h` defines the generic PowerPlay power-state model shared by hardware-manager and policy code. It describes how a logical power state is classified, validated, linked into lists, constrained by display/PCIe/memory/temperature properties, and translated into hardware-specific state data.

## Important APIs/data structures

- `struct pp_hw_power_state` is a minimal hardware-specific payload with a `magic` field; larger ASIC-specific payloads can be embedded through `pp_power_state.hardware`.
- `struct pp_power_state` is the full logical state. It includes `id`, ordered/all-state list links, classification, validation, PCIe, display, memory, temperature, software algorithm, UVD clock, and hardware blocks.
- `enum PP_StateUILabel` labels policy categories such as battery, balanced, performance, and BACO.
- `enum PP_StateClassificationFlag` defines bit flags for boot, thermal, limited power source, forced, 2D/3D performance, UVD variants, ACPI, BACO, ULV, and DC/AC overdrive templates.
- `struct PP_StateClassificationBlock`, `PP_StateValidationBlock`, `PP_StatePcieBlock`, `PP_StateDisplayBlock`, `PP_StateMemroyBlock`, and `PP_StateSoftwareAlgorithmBlock` are sub-blocks of `pp_power_state`.
- `struct PP_TemperatureRange` stores edge, hotspot, memory, emergency, critical, and software CTF thresholds in units defined by `PP_TEMPERATURE_UNITS_PER_CENTIGRADES`.
- `struct pp_clock_engine_request` captures multimedia/display/client clock requests for SCLK, MCLK, ICLK, EVCLK, ECCLK, VCLK, DCLK, overdrive, thresholds, CU count, and profiling state.

## Control flow

This header is declarative. A typical flow is that PPTable parsing or policy code creates `pp_power_state` entries, links them through `PP_StateLinkedList`, marks them with classification and validation blocks, and hardware-manager code later picks current/requested states for transition. Clock-engine requests flow from clients into power-management code, which interprets requested clocks and flags against the current state constraints.

## Dependencies

The header uses fixed-width integer types and `bool`, expected from kernel include context. It is included by `hwmgr.h` and `pp_thermal.h`, and its temperature structure is reused by thermal policy tables.

## Integration points

`pp_power_state` is consumed by the hardware manager through pointers such as `current_ps`, `request_ps`, `boot_ps`, and `uvd_ps`. It also feeds state-adjustment callbacks, PPTable entry retrieval, performance-level queries, and thermal controller setup. `pp_clock_engine_request` is an integration record for clients requesting specific media or display clock behavior.

## Risks

Several fields carry implicit units and policy meanings that must match consumers. The misspelled `PP_StateMemroyBlock` name is part of the interface and should not be corrected casually. `PP_StateClassificationFlags` is an unsigned integer typedef, while the classification block stores a single `enum PP_StateClassificationFlag`; callers need to be clear whether they are storing one flag or a bitmask. Linked-list fields use `pp_power_state *` rather than kernel `list_head`, so list manipulation must match this custom layout.

## Test/build signals

Compile signals include successful inclusion from `hwmgr.h` and `pp_thermal.h`. Runtime signals include PPTable state enumeration, correct state count and IDs, stable boot/request/current transitions, display validation behavior, UVD clock selection, and temperature range propagation into thermal controller setup.
