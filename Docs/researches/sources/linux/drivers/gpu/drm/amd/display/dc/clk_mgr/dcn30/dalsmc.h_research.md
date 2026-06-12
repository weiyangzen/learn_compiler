# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dalsmc.h

## Purpose

This header defines the temporary DAL-to-SMU message ABI used by DCN30 clock-manager SMU mailbox code.

## Important APIs/Data Structures

- `DALSMC_VERSION` identifies the expected message header version.
- `DALSMC_Result_*` constants define SMU response codes.
- `DALSMC_MSG_*` constants enumerate mailbox messages for version queries, DRAM table address setup, watermark table transfers, hard min/max clock requests, DPM frequency queries, display count, MALL refresh, DF cstate, PME, and SmartAccess.

## Control Flow

There is no executable control flow. The constants are consumed by SMU message senders, which write IDs to `DAL_MSG_REG` and interpret `DAL_RESP_REG` against the result constants.

## Dependencies

The header is standalone and guarded by `DALSMC_H`. It is included by `dcn30_clk_mgr_smu_msg.c` and `dcn30m_clk_mgr_smu_msg.c`.

## Integration Points

It is the local firmware-message contract between display clock-manager code and PMFW/SMU for DCN30. `dcn30_smu_check_msg_header_version()` explicitly compares firmware response against `DALSMC_VERSION`.

## Risks

The comment marks the file as temporary until the definitions exist in a proper location, so drift from firmware headers is a key risk. Message ID mismatches would cause wrong SMU actions even if the C code compiles. The header only defines numeric constants and does not enforce parameter packing.

## Test/Build Signals

Build signals are successful compilation of the DCN30 SMU message files. Runtime signals include `GetMsgHeaderVersion` returning `DALSMC_VERSION` and SMU operations returning `DALSMC_Result_OK`.
