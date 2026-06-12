# Research: sources/linux/drivers/gpu/drm/amd/pm/legacy-dpm/sislands_smc.h

## Purpose

`sislands_smc.h` defines the packed Southern Islands firmware ABI for SMC power-management tables and declares the SI SMC access helpers. It is the contract between host-side legacy DPM code and the SMC firmware memory layout.

## Important APIs/data structures

- Packed structures under `#pragma pack(push, 1)` define firmware-visible layouts: DPM2 levels/status/parameters, PAPM parameters/status, SCLK/MCLK/voltage values, hardware performance levels, software states, voltage masks, fan tables, CAC configuration, memory controller register tables, SPLL divider tables, and DTE configuration.
- `SISLANDS_SMC_STATETABLE` is the central firmware state table, containing initial/ACPI/ULV states plus a flexible driver state and an array of DPM levels.
- `SI_SMC_SOFT_REGISTER_*` and `SISLANDS_SMC_FIRMWARE_HEADER_*` macros define offsets used to find firmware-owned tables and soft registers.
- Function declarations expose `amdgpu_si_copy_bytes_to_smc()`, firmware loading, SMC start/reset/clock, message sending, inactivity waiting, and SRAM dword access.

## Control flow

This header has no executable flow, but its layout drives host-side serialization. DPM code fills host-side SI structures, converts them into these packed structures, discovers firmware offsets from the header constants, and writes the bytes into SMC SRAM with the declared helpers.

## Dependencies

It includes `ppsmc.h` for `PPSMC_Msg` and `PPSMC_Result` definitions. The declarations rely on `struct amdgpu_device`, kernel integer types, and the implementation in `si_smc.c`. The packed struct layout must match the SMC firmware binary exactly.

## Integration points

This header connects legacy SI DPM table generation, firmware loading, fan control, CAC/PowerTune, DTE, memory timing, and SMC messaging. It is included by `si_dpm.h`, which embeds scratch copies of several SMC tables inside `struct si_power_info`.

## Risks

Any field reordering, packing change, type-width change, or array-size mismatch can break firmware parsing. Several structures use flexible or fixed-size trailing arrays whose host-side allocation and copy lengths must be correct. Offset macros are firmware-version-sensitive; using an offset from the wrong firmware generation would write valid-looking data to the wrong SRAM location.

## Test/build signals

Build signals are successful compilation of SI legacy DPM code against this ABI. Runtime confidence comes from successful SMC firmware header parsing, table writes at expected offsets, fan/CAC/DTE operation, and stable DPM transitions across boot, ACPI, ULV, and driver states.
