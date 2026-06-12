# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/vega12_ppsmc.h

## Purpose

`vega12_ppsmc.h` defines the Vega12 SMU mailbox message ABI. It is the command list used by driver code to negotiate firmware versions, control feature masks, set workload and power limits, transfer tables, query or set DPM clocks by frequency, configure Gemini/link/fan/DIDT/GFXOFF/ACG behavior, and read serial or power-limit data.

## Important APIs and Data Structures

There are no functions or payload structures. The exported constants are the API.

Important definitions:

- `SMU_UCODE_VERSION` is `0x00270a00`.
- Result codes include OK, Failed, UnknownCmd, CmdRejectedPrereq, and CmdRejectedBusy.
- `PPSMC_Result` is `uint16_t`; `PPSMC_Msg` is `int`.

Message groups include:

- Version/interface queries: test, SMU version, driver interface version.
- Feature-mask control: allowed low/high masks, enable/disable all, enable/disable low/high, get enabled low/high.
- Workload, PPT limit, driver/tools DRAM address setup, table transfer, default/backup PP table selection, BTC, and I2C bus ownership.
- Voltage/power/reset/BACO control: floor SOC voltage, soft reset, BACO monitor/cancel/entry.
- DPM frequency control: set soft/hard min/max by frequency, get min/max frequency, get frequency by index, get current DPM clock frequency, get SS voltage by DPM.
- Memory/channel/Gemini/link/PCIe controls.
- OverDrive, deep sleep DCEFCLK, AC/DC interrupt/source notification, UCLK fast switch/down hysteresis, driver reset, fan, unload preparation, DRAM logging, DIDT, display count, margin removal, serial number read, virtual DRAM address setup, ACG/GFXOFF, PPT/DC-mode queries.

`PPSMC_Message_Count` is `0x56`.

## Control Flow

This header supports a table-transfer and frequency-based runtime flow:

1. Driver checks firmware and driver-interface version.
2. Driver configures allowed/enabled SMU feature masks.
3. Driver programs DRAM addresses and transfers typed tables using IDs from the Vega12 driver-interface header.
4. Runtime policy sets workload/PPT and soft/hard min/max clocks by frequency rather than by only per-domain index messages.
5. Display, fan, BACO, ACG, GFXOFF, and telemetry-related operations use dedicated mailbox commands.

The low/high feature-mask messages imply a two-register control flow even though the Vega12 interface header defines 32 feature bits in the visible section.

## Dependencies

The file depends on fixed-width integer types. It uses balanced `#pragma pack` directives but declares no packed structures.

It is coupled to Vega12 SMU firmware and the Vega12 driver-interface tables in `vega12/smu9_driver_if.h`. Message values differ from Vega10 despite overlapping names.

## Integration Points

The SMU manager integrates by writing these message IDs into SMC mailbox registers. Table-transfer messages integrate with `TABLE_PPTABLE`, `TABLE_WATERMARKS`, `TABLE_SMU_METRICS`, `TABLE_DRIVER_SMU_CONFIG`, `TABLE_ACTIVITY_MONITOR_COEFF`, and `TABLE_OVERDRIVE`.

Hardware-management policy integrates through feature masks, workload masks, DPM frequency controls, PPT limit, and power-source notification.

Display and board features integrate through Gemini, PCIe override, link DPM, deep-sleep DCEFCLK, display count, fan controls, DIDT configuration, ACG, and GFXOFF commands.

## Risks

Vega12 message IDs are not interchangeable with Vega10 or Vega20. For example, feature-mask and table-transfer commands occupy different numeric ranges from Vega10.

Frequency-based DPM messages require packed parameters outside this file. Passing an index where firmware expects a packed clock/frequency argument will compile but fail at runtime.

Feature-mask commands split low and high words. Callers must preserve bit ordering across both message halves and handle firmware rejection of unsupported features.

The header provides no validation for table-transfer ordering. Transferring tables before setting driver DRAM addresses or before checking interface version can lead to rejected or misinterpreted tables.

## Test and Build Signals

Build validation should catch missing constants in Vega12 SMU manager code.

Runtime signals include successful version/interface checks, feature-mask programming, PP table upload, metrics readback, workload switching, soft/hard frequency limit changes, fan target updates, display-count notification, GFXOFF allow/disallow, and BACO monitor/entry behavior.

Error-path tests should cover busy/prerequisite rejection for table transfers, I2C bus ownership, BACO entry, and feature-mask changes while dependent firmware features are active.
