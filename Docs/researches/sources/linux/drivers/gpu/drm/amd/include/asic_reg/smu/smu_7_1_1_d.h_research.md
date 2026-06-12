# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_1_d.h

## Purpose
This header is the SMU 7.1.1 register-address definition table for the AMD DRM driver. It exposes preprocessor symbols for memory-mapped and indirect SMU-related hardware registers, allowing C code to refer to stable names such as `mmSMC_IND_INDEX`, `mmSMC_MESSAGE_0`, `ixCG_SPLL_FUNC_CNTL`, `ixDPM_TABLE_1`, and `ixROM_CNTL` instead of embedding raw numeric offsets.

The file is declarative. It does not implement SMU logic, but it is part of the hardware ABI between the Linux AMDGPU driver and SMU 7.1.1-era ASIC register blocks. The values are therefore as important as function bodies in normal C code: callers compile these constants into register access sequences.

## Important APIs/Data Structures
- Include guard: `SMU_7_1_1_D_H` prevents duplicate macro definitions when multiple AMDGPU headers include the same generated register table.
- `mm*` register symbols name direct MMIO aperture offsets, especially indirect index/data ports and SMC message/response argument registers.
- `ix*` register symbols name indexed or indirect register addresses used through an index/data access path.
- GCK/SMC/SMU/ROM indirect access pairs define repeated index/data windows: `mmGCK*_GCK_SMC_IND_INDEX`, `mmGCK*_GCK_SMC_IND_DATA`, `mmSMC_IND_INDEX_*`, `mmSMC_IND_DATA_*`, `mmSMU_IND_INDEX_*`, `mmSMU_IND_DATA_*`, and `mmROM*_ROM_SMC_IND_*`.
- SMC host-message interface constants cover `mmSMC_MESSAGE_0` through `mmSMC_MESSAGE_11`, `mmSMC_RESP_*`, and `mmSMC_MSG_ARG_*`.
- Clock, PLL, thermal, power, and ROM register groups include `ixCG_*`, `ixGCK_*`, `ixSPLL_*`, `ixTHM_*`, `ixGENERAL_PWRMGT`, `ixSCLK_*`, `ixPWR_*`, `ixLCAC_*`, and `ixROM_*`.
- Large sequential table regions model SMU RAM/register tables: `ixMCARB_DRAM_TIMING_TABLE_1` through `_96`, `ixMC_REGISTERS_TABLE_1` through `_81`, `ixDPM_TABLE_1` through `_370`, `ixSOFT_REGISTERS_TABLE_*`, and `ixSMU_PM_STATUS_*`.

## Control Flow
There is no runtime control flow in this header. During preprocessing, the include guard either admits the macro table once or suppresses repeat inclusion. After inclusion, driver code controls hardware flow by passing these numeric constants into AMDGPU register access helpers.

The implied hardware access flow is:
- Select an indirect register through an `*_IND_INDEX` MMIO register.
- Read or write its payload through the paired `*_IND_DATA` register.
- For SMC firmware commands, write optional arguments through `mmSMC_MSG_ARG_*`, send a command via `mmSMC_MESSAGE_*`, then poll or read the paired `mmSMC_RESP_*` register.

## Dependencies
- The header depends only on the C preprocessor and has no includes of its own.
- It is expected to be consumed with other generated SMU 7.1.1 headers that define bit masks, shifts, or enumerated field values for the addresses listed here.
- Runtime users depend on AMDGPU register I/O helpers and on the ASIC generation matching these numeric addresses.

## Integration Points
- Integrates with the AMD DRM/AMDGPU hardware bring-up and power-management code that talks to the SMU firmware.
- Supplies address constants for clock and PLL programming, thermal monitoring, dynamic power management tables, memory-controller timing tables, LCAC controls, GPIO pads, ROM access, and SMU firmware status/communication paths.
- Pairs naturally with `smu_7_1_1_enum.h`, which supplies command IDs and field enumerations used when programming registers defined here.
- Because symbols are preprocessor macros, integration is compile-time only; no linker symbol is emitted.

## Risks
- Incorrect constants can cause reads or writes to the wrong hardware register, which may hang the GPU, corrupt firmware communication, or destabilize power and thermal management.
- The repeated index/data windows reuse nearby numeric offsets; confusing direct `mm*` offsets with indirect `ix*` addresses is a plausible integration error.
- Many table entries are long sequential ranges. Off-by-one edits, missing entries, or accidental renumbering in the DPM, MC, ROM, or PM status tables would compile cleanly but break runtime hardware behavior.
- The file is generated-style hardware documentation. Manual cleanup that changes spelling, casing, or numeric values can break downstream code expecting exact macro names.
- Some aliases map to the same values, such as base SMC/GCK/SMU indirect ports and instance-specific names; deduplicating them would remove useful compatibility names.

## Test/Build Signals
- Basic signal: any C translation unit that includes this header should preprocess and compile without duplicate macro or missing-symbol errors.
- Stronger build signal: AMDGPU targets using SMU 7.1.1 register access should compile with their companion register mask and enum headers.
- Runtime signal, outside this static header, would come from successful SMU firmware message exchange, DPM table access, thermal status reads, and ROM/SMC indirect reads on matching hardware.
- Static review signal: generated ranges should remain monotonically spaced where the source table is sequential, especially MC timing, DPM, ROM software data, and SMU PM status ranges.
