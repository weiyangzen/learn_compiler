# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu7_ppsmc.h

## Purpose
This header defines PPSMC command, result, flag, event, and fan-control constants for SMU7-era powerplay firmware messaging. It is the message ID contract used by the host driver when sending commands to the SMC.

## Important APIs/Data Structures
The main exported scalar types are `PPSMC_Result` and `PPSMC_Msg`, both `uint16_t`. The file defines result codes such as `PPSMC_Result_OK`, `PPSMC_Result_Failed`, and `PPSMC_Result_UnknownCmd`, plus the `PPSMC_isERROR(x)` helper macro. Message IDs cover halt/resume, DPM enable/disable and force controls, UVD/VCE/ACP/SAMU power, voltage/thermal control, PCIe DPM, ULV, CAC, package power, DRAM logging, BACO/VDDGFX, firmware loading, clock gating, telemetry, AVFS, LED, CU power gating, DIDT, secure SRBM access, and generic address/data access.

## Control Flow
The file has no runtime control flow. It defines the numeric command vocabulary that driver code uses to drive firmware state machines. Firmware returns `PPSMC_Result` values that host code can classify with `PPSMC_isERROR`.

## Dependencies
It depends only on fixed-width integer typedefs and uses 1-byte packing around the declarations. It does not include other headers directly. Some commands use `uint32_t` casts among mostly `uint16_t` message constants, so callers should use the declared message type carefully.

## Integration Points
This header is consumed by code that writes SMC message registers/mailboxes. It integrates with the DPM table headers because many table fields are activated through matching PPSMC messages, such as DPM enable masks, voltage override, fan targets, AVFS enablement, DRAM logging, and CU power gating.

## Risks
Message values are firmware ABI constants and cannot be renumbered. Typographical inconsistencies such as `PPSM_MSG_*` without the `C` and mixed `DMCUSMC_MSG_*` names may be intentional ABI names and should not be normalized. `PPSMC_isERROR` only checks bit `0x80`, so callers must know which result ranges encode errors.

## Test/Build Signals
Build signals are simple macro/type resolution. Runtime signals are successful SMC command responses, correct handling of `NotNow` versus hard failure, and no unknown-command responses for messages expected by the loaded firmware.
