# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/rv_ppsmc.h

## Purpose

`rv_ppsmc.h` defines Raven PPSMC result codes and message IDs used by the host driver when sending commands to the SMU. It is a compact firmware command ABI header.

## Important APIs/data structures

- `PPSMC_Result_OK`, `PPSMC_Result_Failed`, `PPSMC_Result_UnknownCmd`, `PPSMC_Result_CmdRejectedPrereq`, and `PPSMC_Result_CmdRejectedBusy` define command result values.
- `PPSMC_MSG_*` macros enumerate Raven SMU commands for version queries, GFX power, GFXOFF, ISP/VCN/SDMA power, hard-min and soft-max clocks, display count, power-limit query, driver DRAM address setup, table transfer, reset, overdrive, voltage/frequency requests, MMHub power gating, GPU state change, and busy queries.
- `PPSMC_Message_Count` is `0x42`.
- `typedef uint16_t PPSMC_Result` and `typedef int PPSMC_Msg` define the result and message scalar types.

## Control flow

The header is data-only. Host code sends a `PPSMC_MSG_*` value, optionally with a parameter, through an SMU message function and reads a `PPSMC_Result` response. Table-transfer commands are expected to be paired with driver DRAM address setup commands.

## Dependencies

The header uses `uint16_t`, expected from kernel fixed-width type includes. It uses `#pragma pack(push, 1)`/`pop`, although this file defines only scalar typedefs and macros.

## Integration points

The message IDs integrate with the `send_msg_to_smc` and `send_msg_to_smc_with_parameter` callbacks defined in `hwmgr.h`. Raven-specific power-management code uses these constants for SMU versioning, power-gating, DPM constraints, display clock constraints, and table exchange.

## Risks

Message numeric values are firmware ABI and must not drift from the Raven SMU firmware. `PPSMC_Msg` is a signed `int` even though message IDs are non-negative constants; validation should reject out-of-range values. Busy or prerequisite rejection responses require caller retry or ordering logic, which is not encoded in this header.

## Test/build signals

Compile signals include successful inclusion in Raven SMU code and no enum/macro conflicts. Runtime signals include `GetSmuVersion` and `GetDriverIfVersion` succeeding, table transfers returning expected status, and power-gating or hard-min clock messages producing expected SMU state changes.
