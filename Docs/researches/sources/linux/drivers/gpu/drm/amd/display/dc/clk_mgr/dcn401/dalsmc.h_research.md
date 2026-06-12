# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dalsmc.h

## Purpose

This header defines the DCN401 DAL-to-SMC message namespace and response codes used by the DCN401 clock-manager SMU message wrapper. It is a compact firmware protocol map for clock, DPM, watermark, display-count, power-state, and hard-min status messages.

## Important APIs and Data Structures

- `DALSMC_VERSION` is `0x1`, used by the driver to validate the message-header version reported by firmware.
- Response codes include OK, failed, unknown command, prerequisite rejection, and busy rejection values.
- Message IDs cover SMU version checks, driver interface version checks, DRAM address setup, table transfer, hard-min/hard-max frequency control, DPM frequency queries, DC-mode maximums, deep-sleep DCFCLK, display count, DF C-state, PME workaround, FCLK/UCLK pstate controls, CAB for UCLK, hard-min status, DMCUB wait behavior, DRR status, active/idle/SubVP UCLK/FCLK hardmins, and UMC channel count.
- `FclkSwitchAllow_e` defines allow/disallow values for FCLK switching support.

## Control Flow

The header does not execute code. Its constants are consumed by SMU message helpers that write a message ID and argument to DAL message registers, then wait for a response. The `DALSMC_Message_Count` value gives a protocol boundary for the defined messages.

## Dependencies

This header is self-contained and does not include other files. It is used with `dcn401_clk_mgr_smu_msg.c`, which also includes `dcn401_smu14_driver_if.h` for table IDs and PPCLK values.

## Integration Points

`dcn401_clk_mgr_smu_msg.c` maps each public DCN401 SMU helper to one of these message IDs. `dcn401_clk_mgr.c` indirectly depends on these constants through helpers for DPM table reads, hard-min programming, watermark notification, PME workaround, display count, DRR/FAMS controls, and UCLK/FCLK pstate coordination.

## Risks

The file is an ABI map to PMFW, so any mismatch in message ID values or expected parameter packing can break runtime clock programming. Some comments reference PMFW-specific issue/history context, making firmware version compatibility important. Since the header has no include guard around type namespace beyond `DALSMC_H`, message-name collisions are avoided only by using the `DALSMC_` prefix consistently.

## Test and Build Signals

Static build validation is simple because the header is self-contained. Runtime validation comes from successful `GetMsgHeaderVersion`, `GetDriverIfVersion`, DPM frequency queries, and hard-min programming through the DCN401 SMU helper layer.
