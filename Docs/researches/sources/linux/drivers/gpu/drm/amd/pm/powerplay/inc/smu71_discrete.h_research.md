# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu71_discrete.h

## Purpose
This header defines the packed SMC-facing data layout for SMU 7.1 discrete GPUs. It specializes the common SMU71 model with voltage rails, graphics and memory DPM levels, PCIe link levels, ACPI/ULV states, fan control, memory-controller register tables, power fuses, CAC collection tables, and runtime scoreboards used by firmware and the host driver to exchange power-management state.

## Important APIs/Data Structures
The primary ABI structure is `SMU71_Discrete_DpmTable`, which aggregates PID controllers, SMIO voltage masks, voltage tables, DPM level arrays, boot levels, thermal limits, BAPM/DTE coefficients, boot voltages, power limits, and TDP targets. Level structures include `SMU71_Discrete_GraphicsLevel`, `SMU71_Discrete_MemoryLevel`, `SMU71_Discrete_LinkLevel`, `SMU71_Discrete_UvdLevel`, and `SMU71_Discrete_ExtClkLevel`. Support structures include `SMU71_Discrete_MCRegisters`, `SMU71_Discrete_FanTable`, `SMU71_MclkDpmScoreboard`, `SMU71_UlvScoreboard`, `SMU71_VddGfxScoreboard`, `SMU71_AcpiScoreboard`, `SMU71_Discrete_PmFuses`, and CAC/log tables.

## Control Flow
The file has no executable control flow. Its control model is table-driven: the host populates packed DPM, voltage, fuse, fan, and MC-register tables; the SMU firmware consumes them and updates scoreboards/log buffers as DPM, ULV, ACPI, thermal, and voltage transitions occur.

## Dependencies
It includes `smu71.h` and relies on SMU71 constants such as maximum level counts, DTE dimensions, and PID controller definitions. `#pragma pack(push, 1)` is conditional on `SMC_MICROCODE`, making binary layout dependent on build context. `CAC_ACC_NW_NUM_OF_SIGNALS` is only defined when `SMU__DGPU_ONLY` is set.

## Integration Points
This header integrates with the AMD powerplay backend that builds SMC tables for discrete SMU71 hardware. Firmware tables referenced by this file connect graphics SCLK, memory MCLK, PCIe, UVD/VCE/ACP/SAMU clocks, thermal inputs, GPIOs, SMIO voltage control, BAPM, and CAC telemetry.

## Risks
The file is an ABI contract: field order, packing, array dimensions, and conditional macros must match firmware exactly. `CAC_ACC_NW_NUM_OF_SIGNALS` can be undefined if included without the expected discrete macro. Function pointers in scoreboards are meaningful only in firmware context and are unsafe to treat as portable host ABI data. Several fields are reserved or padded, so cleanup refactors risk breaking layout.

## Test/Build Signals
Good signals are successful compilation of the AMD PM powerplay code with `smu71.h`, no struct redefinition conflicts, and firmware table upload paths accepting the generated table sizes. Runtime signals would include stable DPM transitions, fan response, AC/DC GPIO handling, memory clock switching, and CAC/log table reads without SMC errors.
