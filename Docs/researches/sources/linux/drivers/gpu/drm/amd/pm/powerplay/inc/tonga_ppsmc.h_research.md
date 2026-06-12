# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/tonga_ppsmc.h

## Purpose

`tonga_ppsmc.h` defines the Tonga/SMU7-generation PowerPlay SMC message, result, flag, and event-status constants. It is the message dictionary used by driver code when communicating with firmware through SMC mailbox registers.

Despite the name, the header includes a broad SMU7-era command range covering DPM, thermal, voltage, power gating, ucode loading, metadata loading, display notifications, BACO, telemetry, and debug-oriented commands.

## Important APIs and Data Structures

There are no functions or complex structures. The key exported API is the numeric `PPSMC_MSG_*` and `PPSMC_Result_*` namespace.

Important constants:

- Software-state flags: DC, UVD, VCE, and PCIe x1.
- Thermal protection types: internal, external, and none.
- System flags for GPIO DC detection, step VDDC, GDDR5, regulator hot, and channel count.
- DPM2 flags for TDP clamping, power shift, and OCP.
- Display watermark levels: low and high.
- State flags for pulse skip, power boost, TDP fault behavior, deep sleep throttle/bypass, and related policy.
- Fan-control modes and `enum FAN_CONTROL`.
- Result codes: OK, NoMore, NotNow, Failed, UnknownCmd, and UnknownVT, plus `PPSMC_isERROR()`.

Message IDs cover:

- Generic control: halt, resume, forced levels, thermal interrupt, AC/DC, state switching, CAC, fan control, display presence, ULV, DPM sweeps, and data-cache/instruction-cache flush.
- Trinity/APU-style power messages for DPM config, voltage, thermal, UVD/VCE/DCE/ACP/SAMU/SDMA/IOMMU power, PCIe, and NBDPM.
- DPM enable/disable and mask get/set messages for SCLK, MCLK, LCLK, UVD, VCE, ACP, SAMU, and PCIe.
- PM status logging, package power limits, OverDrive target TDP, DPM freeze/unfreeze, DRAM logging, deep sleep, AC/DC GPIO interrupts, thermal overdrive, fan limits, BACO, VDDGFX, ucode/VBIOS loading, metadata loading, clock-gating feature control, device-running query, and telemetry calibration/slope/offset queries.

`typedef uint16_t PPSMC_Result` and `typedef uint16_t PPSMC_Msg` document the message/result width for this generation.

## Control Flow

This header does not execute control flow. It defines the values used in SMC mailbox sequences:

1. Driver optionally writes a parameter to the SMC argument register.
2. Driver writes one of the `PPSMC_MSG_*` IDs to the message register.
3. Driver waits for a nonzero SMC response.
4. Driver interprets the response using `PPSMC_Result_*` values.

Groups of messages imply higher-level flows such as firmware loading (`DRV_DRAM_ADDR_*`, `SMU_DRAM_ADDR_*`, `LoadUcodes`), DPM mask updates (`*_SetEnabledMask`), DPM freezes before table edits, and fan/thermal controller startup or shutdown.

## Dependencies

The file depends on fixed-width integer types being available to define `uint16_t` typedefs and constants.

It is coupled to firmware that assigns these exact message IDs and response codes. Driver implementations such as the CI SMU manager send several of these messages by name.

Because the header uses `#pragma pack(push, 1)` without defining structures, the packing directive mainly protects any future additions and must remain balanced with `#pragma pack(pop)`.

## Integration Points

SMU manager implementations integrate by sending these constants through mailbox register helpers. In the listed source set, `ci_smumgr.c` uses messages such as `PPSMC_MSG_SCLKDPM_FreezeLevel`, `PPSMC_MSG_SCLKDPM_UnfreezeLevel`, `PPSMC_MSG_MCLKDPM_FreezeLevel`, `PPSMC_MSG_MCLKDPM_UnfreezeLevel`, `PPSMC_MSG_UVDDPM_SetEnabledMask`, and `PPSMC_MSG_VCEDPM_SetEnabledMask`.

Power management policy integrates through DPM, ULV, power containment, fan, thermal, display, and power-gating message groups.

Firmware-loading paths integrate through the ucode/VBIOS/metadata messages in the `0x240` through `0x263` range.

## Risks

Message IDs are firmware ABI. Reusing a constant with the wrong ASIC or SMU firmware generation can trigger unrelated behavior because many generations reuse small numeric ranges differently.

Some message values overlap in older Trinity-specific definitions, such as shared numeric values around SPMI/LCLK and UVD DPM config. Callers must know the active firmware command table.

The error macro checks bit `0x80`, but explicit failure codes are high values such as `0xFF`, `0xFE`, and `0xFD`. Callers should still compare exact result values where behavior differs.

Because this header has no type-safe grouping, any `uint16_t` can be passed as a message. Build success does not prove the selected command is supported by the active firmware.

## Test and Build Signals

Build validation catches missing constants and type-width mismatches in SMC manager code.

Runtime signals include successful responses to basic messages such as halt/resume or get-frequency, correct DPM mask programming, successful UVD/VCE power transitions, working fan-control startup, and successful ucode/VBIOS load sequences.

Negative validation should include unsupported-message handling, busy/prerequisite failure handling where firmware returns an error, and ensuring the driver does not send Tonga/SMU7 message IDs to SMU9 or SMU10 firmware.
