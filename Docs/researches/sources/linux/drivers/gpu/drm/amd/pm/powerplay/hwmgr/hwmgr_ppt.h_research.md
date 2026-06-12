# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/hwmgr_ppt.h

## Purpose

`hwmgr_ppt.h` defines common PowerPlay table data structures used by legacy hardware-manager PP table parsing. It models clock/voltage dependencies, multimedia clock dependencies, voltage lookup entries, PCIe entries, and GPIO table data.

## Important APIs/data structures

- `phm_ppt_v1_clock_voltage_dependency_record/table` stores a clock plus voltage indices/values, phase data, CKS parameters, and SCLK offset.
- `phm_ppt_v1_mm_clock_voltage_dependency_record/table` stores UVD/VCE/ACP/SAMU clock and voltage dependency records.
- `phm_ppt_v1_voltage_lookup_record/table` stores calculated/base/CAC voltage values.
- `phm_ppt_v1_pcie_record/table` stores PCIe generation, lane width, and associated SCLK data.
- `phm_ppt_v1_gpio_table` stores the VRHot-triggered SCLK DPM index.

## Control flow

This header has no executable flow. Processed PP table code allocates these flexible-array tables, fills `count`, and consumes the records during backend DPM table construction.

## Dependencies

It includes `hardwaremanager.h`, `smumgr.h`, and `atom-types.h`, tying the structures to the legacy hwmgr, SMU manager, and AtomBIOS table domains. The flexible array members depend on callers allocating enough memory for `count` records.

## Integration points

Chip-specific PP table processing and hwmgr backends use these tables to translate firmware/BIOS power data into runtime DPM clocks, voltage lookup tables, PCIe policies, multimedia clock levels, and GPIO/VRHot behavior.

## Risks

The structures expose flexible arrays with no intrinsic bounds checking; allocation and `count` validation must happen in table parsers. Units are implicit and must match the surrounding PP table conventions. Mixing voltage indices with concrete voltage values increases the risk of using the wrong field for a given ASIC generation.

## Test/build signals

Build signals come from PP table parser and backend compilation. Runtime signals include successful PP table parsing, valid DPM level counts, correct PCIe lane/gen behavior, multimedia clock switching, and VRHot throttling behavior on supported hardware.
