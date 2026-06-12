# Research: sources/linux/drivers/gpu/drm/amd/pm/legacy-dpm/ppsmc.h

## Purpose

`ppsmc.h` defines the legacy PowerPlay-to-SMC firmware message vocabulary and related firmware flags used by legacy AMDGPU DPM code. It gives driver code stable numeric IDs for SMC commands such as DPM enablement, forced levels, CAC/BAPM, thermal control, media DPM, power gating, NB DPM, PCIe DPM, firmware loading, and fan limits.

## Important APIs/Data Structures

- `PPSMC_Result` is an 8-bit firmware result type with `PPSMC_Result_OK` and `PPSMC_Result_Failed`.
- `PPSMC_Msg` is a 16-bit firmware message type used by Kaveri SMU helper prototypes.
- `PPSMC_MSG_*` macros define message IDs. Important groups include:
  - Generic control: halt/resume, switch state, force high/low/no forced level, minimum power.
  - Thermal and voltage: enable/disable thermal interrupt, thermal/voltage control disable, DTE, thermal DPM.
  - Power/policy: CAC, BAPM, ULV, TDP/package power limits, PowerTune/OverDrive target TDP.
  - Kaveri/Cik/Kabini media and clocks: SCLK/MCLK/UVD/VCE/ACP/SAMU DPM enable, disable, enabled-mask, force/unforce/freeze.
  - Power gating: UVD, VCE, ACP, SAM/SAMU power on/off.
  - NB/PCIe: NB DPM enable/disable and PCIe DPM messages.
  - Firmware data transfer: DRV/SMU DRAM address and microcode loading messages.
- State/system flag macros describe software state flags, thermal protection types, display watermarks, fan-control modes, system flags, and extra AC/DC behavior flags.

## Control Flow

This header has no executable control flow. Runtime code passes these constants to SMU mailbox helpers. For example, `kv_smc.c` sends a `PPSMC_Msg` through `amdgpu_kv_notify_message_to_smu()`, while `kv_dpm.c` selects specific macros based on requested DPM, power-gating, BAPM, CAC, ULV, and forced-performance operations.

## Dependencies

The file depends on fixed-width integer types being available through the includer. It uses `#pragma pack(push, 1)` / `#pragma pack(pop)` around its definitions, although the content is primarily macros and typedefs rather than packed structs.

## Integration Points

`kv_dpm.h` includes this header so Kaveri SMU helper prototypes can use `PPSMC_Msg`. `kv_dpm.c` and `kv_smc.c` use the message macros as the firmware ABI for mailbox commands. The numeric values must remain consistent with the target SMU firmware family.

## Risks

- Message ID changes are ABI-sensitive. A wrong numeric value can send an unintended firmware command.
- Some macros are duplicated or aliased, such as `PPSMC_MSG_PCIeDPM_Disable` and display message aliases; cleanup must avoid changing behavior.
- `PPSMC_Msg` is 16-bit while a few TN-era messages are defined as 32-bit constants. Call paths must use message IDs that fit the helper and firmware path being targeted.
- The header groups several ASIC generations together, so using a valid macro on the wrong firmware generation may fail or be ignored.

## Test/Build Signals

Compile signals include availability of integer typedefs and no duplicate-definition warnings severe enough to fail the build. Runtime validation depends on SMU response codes: successful DPM enable/disable, forced-level changes, media DPM toggles, CAC/BAPM operations, and power-gating transitions indicate that the selected message IDs match the firmware.
