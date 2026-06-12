# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/vega20_ppsmc.h

## Purpose

`vega20_ppsmc.h` defines the Vega20 SMU mailbox message ABI. It is closely related to the Vega12 message set but diverges for Vega20-specific capabilities such as WAFL test, FCLK/GFXCLK ratio control, XGMI mode, AFLL BTC, BACO exit/workaround, reset/shutdown preparation, multi-GPU fan boost, AVFS voltage query, and DFC state control.

## Important APIs and Data Structures

There are no functions or payload structures. The interface is a set of constants and typedefs.

Important definitions:

- Result codes include OK, Failed, UnknownCmd, CmdRejectedPrereq, and CmdRejectedBusy.
- `PPSMC_Result` is `uint32_t`.
- `PPSMC_Msg` is `uint32_t`.

Message groups include:

- Version/interface and feature-mask control with low/high mask words.
- Workload, PPT limit, DRAM address setup, tools address setup, table transfers, default/backup PP table selection, BTC, and I2C bus ownership.
- Floor SOC voltage, soft reset, BACO monitor/cancel/entry, and BACO exit.
- Soft/hard min/max DPM frequency controls, DPM frequency queries, SS voltage lookup, memory channel configuration, Gemini configuration, link/PCIe controls, and OverDrive.
- Display/power-source/UCLK/fan/DIDT/DRAM logging/serial/virtual-address commands.
- Vega20-specific commands: `PPSMC_MSG_WaflTest`, `PPSMC_MSG_SetFclkGfxClkRatio`, `PPSMC_MSG_SetXgmiMode`, `PPSMC_MSG_RunAfllBtc`, `PPSMC_MSG_PrepareMp1ForReset`, `PPSMC_MSG_PrepareMp1ForShutdown`, `PPSMC_MSG_SetMGpuFanBoostLimitRpm`, `PPSMC_MSG_GetAVFSVoltageByDpm`, `PPSMC_MSG_BacoWorkAroundFlushVDCI`, and `PPSMC_MSG_DFCstateControl`.

`PPSMC_Message_Count` is `0x64`.

## Control Flow

The control model is mailbox-based:

1. Driver queries SMU and driver-interface versions.
2. Driver configures feature masks and table DRAM addresses.
3. Driver transfers PP and runtime tables through `TransferTableDram2Smu` and `TransferTableSmu2Dram`.
4. Runtime code applies workload, power, fan, display, and DPM frequency policies.
5. Platform-specific paths use XGMI, AFLL BTC, FCLK/GFXCLK ratio, BACO, reset, and shutdown messages as needed.

Vega20 comments explicitly leave some message numbers unused and comment out `PPSMC_MSG_GfxDeviceDriverReset`, so callers must not assume the Vega12 command set is fully present.

## Dependencies

The file depends on fixed-width integer types being visible. It has balanced `#pragma pack` directives but no packed structures.

It is coupled to Vega20 SMU firmware and the corresponding driver-interface table definitions. Its result and message typedefs are 32-bit, unlike Vega10/Vega12.

## Integration Points

The header integrates with Vega20 SMU manager code that writes these message IDs and interprets 32-bit responses.

Table-transfer commands integrate with Vega20 PP/runtime tables. Feature-mask messages integrate with firmware feature enablement. DPM messages integrate with clock/power policy. XGMI, multi-GPU fan boost, and BACO commands integrate with board and multi-GPU platform management.

Reset and shutdown preparation messages integrate with driver removal, GPU reset, and system shutdown paths.

## Risks

The 32-bit typedefs are easy to overlook when sharing helper code with Vega10/Vega12, which define narrower result types. Response storage and comparisons should preserve full width.

The message list is similar but not identical to Vega12. Reusing Vega12 code paths can accidentally call missing or repurposed commands, especially around driver reset, ACG, and debug operations.

Several commands imply platform topology or firmware prerequisites, such as XGMI mode, multi-GPU fan boost, and BACO workarounds. Sending them on unsupported boards should be guarded by capability checks.

Parameter encodings are not defined in this file. Frequency, clock-domain, table ID, feature mask, and mode parameters must be constructed according to the matching SMU manager contract.

## Test and Build Signals

Build validation should confirm users store messages and results in compatible types and include the correct header for Vega20.

Runtime validation should cover version/interface query, feature-mask programming, table transfer, DPM frequency controls, metrics/debug data retrieval, fan and display notifications, XGMI mode changes where supported, BACO enter/exit, reset/shutdown preparation, and AFLL BTC paths.

Error tests should cover unsupported platform commands, busy/prerequisite rejection, and ensuring commented or unused message IDs are not sent.
