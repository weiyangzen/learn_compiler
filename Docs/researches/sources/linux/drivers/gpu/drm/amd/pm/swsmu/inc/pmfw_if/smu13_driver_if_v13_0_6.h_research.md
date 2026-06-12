# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_v13_0_6.h

## Purpose
- Defines the SMU13.0.6 interface fragments used for software I2C, error-code reporting, AVFS debug data, clock-domain IDs, UCLK mode, thermal interrupt IDs, throttler masks, and MCA-clear flags.
- Declares `SMU13_0_6_DRIVER_IF_VERSION` as a date-like value (`0x08042024`) and requires version updates for any file change.
- This header is narrower than the full power-play table headers and focuses on host/firmware utility and diagnostics contracts.

## Important APIs/Data Structures
- I2C constants and types include `NUM_I2C_CONTROLLERS`, `MAX_SW_I2C_COMMANDS`, `I2cControllerPort_e`, `I2cSpeed_e`, `I2cCmdType_e`, command config masks, `SwI2cCmd_t`, `SwI2cRequest_t`, and `SwI2cRequestExternal_t`.
- `ERR_CODE_e` names SOC, MMHUB, VCN, JPEG, SDMA, and miscellaneous error sources; `GC_ERROR_CODE_e` names graphics-core error blocks and shares some MP5/SOC codes.
- `PPCLK_e`, `GpioIntPolarity_e`, and `UCLK_DPM_MODE_e` provide small policy enums used by SMU messages.
- `AvfsDebugTableAid_t` and `AvfsDebugTableXcd_t` expose average/min PSM counts and voltages for AID and XCD domains.
- `IH_INTERRUPT_ID_TO_DRIVER`, `IH_INTERRUPT_CONTEXT_ID_THERMAL_THROTTLING`, and `THROTTLER_*` define the host interrupt and thermal mask ABI.
- `ClearMcaOnRead_UE_FLAG_MASK` and `ClearMcaOnRead_CE_POLL_MASK` define flags for MCA clearing behavior.

## Control Flow
- The software I2C path builds a `SwI2cRequestExternal_t`, fills up to 24 command entries, sets read/write and stop/restart bits, and transfers it through the PMFW command path used by the includer.
- Error handling paths decode firmware-provided error-code values using `ERR_CODE_e` or `GC_ERROR_CODE_e`.
- AVFS diagnostics read per-AID or per-XCD debug tables to inspect PSM counts and voltages.
- Thermal alert flow uses the IH interrupt ID/context definitions and then decodes the throttler mask bits.
- Commented `TABLE_*` and `TABLE_TRANSFER_*` definitions document message arguments used with `SMC_MSG_TransferTableDram2Smu` and `SMC_MSG_TransferTableSmu2Dram`, but they are not active macros in this file.

## Dependencies
- Depends on fixed-width integer typedefs and `float`.
- Depends on SMU13.0.6 PMFW using the same error-code numbering, I2C command layout, and interrupt context IDs.
- Depends on surrounding SMU message code for actual table IDs, transfer status definitions, and buffer movement because this header comments those table IDs out.

## Integration Points
- Integrated by SMU13.0.6-specific AMDGPU code for diagnostics, software I2C, MCA/error reporting, AVFS debug reads, and thermal interrupt handling.
- The error enums bridge firmware-originated hardware block codes to driver logs or user-visible RAS diagnostics.
- IH constants connect PMFW thermal events to the host interrupt path.

## Risks
- The table ID definitions are comments, not macros; code must not rely on this header to provide active `TABLE_*` constants.
- `float` fields in AVFS debug tables are ABI-visible and can be sensitive to compiler/layout assumptions across firmware and host definitions.
- Error code enums contain explicit gaps and shared values; callers must not assume dense sequential values.
- `I2C_CONTROLLER_PORT_COUNT` is two while `NUM_I2C_CONTROLLERS` is eight; one counts exposed ports and the other sizes controller slots.

## Test/Build Signals
- Build success verifies users see the diagnostic/I2C typedefs and masks they expect.
- Runtime checks should cover software I2C read/write sequences, thermal IH delivery and mask decoding, MCA clear-on-read flag behavior, AVFS debug table reads, and error-code logging.
- Negative tests should verify command-count bounds and unsupported I2C speeds are not selected.
