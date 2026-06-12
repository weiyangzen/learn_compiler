# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/vega10_ppsmc.h

## Purpose

`vega10_ppsmc.h` defines the Vega10 SMU PowerPlay SMC mailbox ABI: firmware version, result codes, and message IDs. It is the command dictionary used by driver code to control SMU features, table transfers, DPM limits, telemetry, display-related requests, fan targets, BACO, ACG, DIDT, and diagnostic queries.

## Important APIs and Data Structures

There are no functions and no payload structures. The exported API is a set of constants plus typedefs:

- `SMU_UCODE_VERSION` is `0x001c0800`.
- Result codes include OK, Failed, UnknownCmd, CmdRejectedPrereq, and CmdRejectedBusy.
- `PPSMC_Result` is `uint16_t`.
- `PPSMC_Msg` is `int`.

The message list starts with test/version/interface queries, feature enable/disable and enabled-feature query, workload and PPT limit configuration, driver/tools DRAM address setup, table transfer in both directions, default/backup PP table selection, BTC, I2C bus request/release, telemetry configuration, voltage-offset queries, floor SOC voltage, soft reset, BACO monitor/entry, soft min/max DPM level controls by index, current index queries, average frequency/activity queries, temperature queries, OverDrive, UCLK fast switch, DC clamp removal, driver reset, fan RPM/PWM/temperature controls, display-clock requests, DRAM logging, DIDT configuration, display count, serial number reads, virtual DRAM address setup, ACG operations, package-power queries, and PCC throttle/PID updates.

`PPSMC_Message_Count` marks the upper bound as `0x69`.

## Control Flow

This header encodes a mailbox-driven control model:

1. The driver checks SMU and driver-interface compatibility with `GetSmuVersion` and `GetDriverIfVersion`.
2. The driver supplies DRAM addresses for table buffers and tools buffers.
3. Tables are moved with `TransferTableDram2Smu` or `TransferTableSmu2Dram`.
4. Runtime control uses feature masks, workload masks, PPT limits, DPM min/max messages, telemetry requests, and thermal/fan messages.
5. Shutdown or reset paths use messages such as `PrepareMp1ForUnload`, `SoftReset`, or BACO monitor/entry commands.

The paired table-transfer messages integrate with table IDs from `smu9_driver_if.h` and similar SMU9 interface headers.

## Dependencies

The header depends on fixed-width integer types being visible. It uses `#pragma pack(push, 1)` but declares only constants and typedefs.

It depends on Vega10 SMU firmware using the same message IDs and result codes. It also depends on SMU9 driver-interface table definitions for the payloads moved by transfer messages.

## Integration Points

SMU manager code for Vega10 uses these constants to send mailbox commands. `SetDriverDramAddrHigh/Low` and table-transfer messages integrate with driver-allocated table buffers.

Power management code integrates through DPM min/max/current-index messages for GFXCLK, UCLK, UVD, VCE, SOCCLK, and link DPM, plus average clock/activity and temperature query messages.

Thermal/fan control integrates through RPM/PWM/temperature target messages. Display management integrates through display clock, display count, DCEFCLK/deep-sleep, and DC clamp messages. BACO and ACG paths integrate through their dedicated message groups.

## Risks

Message numbers are generation-specific. Vega12 and Vega20 define similar names with different values or missing commands, so code must include and use the header matching the active ASIC.

`PPSMC_Msg` is an `int` while `PPSMC_Result` is 16-bit. Callers that store messages in smaller types should ensure no command value is truncated, although this header's values fit in 16 bits.

The header does not define parameter units. Callers must know whether a message expects an index, frequency, percentage, table ID, bit mask, address half, or packed argument.

Table-transfer commands rely on a previously programmed DRAM address. Sending them before address setup can make firmware read or write the wrong buffer.

## Test and Build Signals

Build signals include successful use by Vega10 SMU manager code and no missing message constants after refactors.

Runtime validation should check version/interface queries, table upload/download, feature enable/disable, DPM min/max changes, sensor queries, fan control messages, display clock requests, and BACO/ACG paths on hardware that supports them.

Error-path validation should verify handling of CmdRejectedPrereq and CmdRejectedBusy, especially around table transfers, BACO, I2C bus ownership, and reset/unload preparation.
