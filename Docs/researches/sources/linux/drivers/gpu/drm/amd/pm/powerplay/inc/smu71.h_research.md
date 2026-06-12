# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu71.h

## Purpose

`smu71.h` defines the SMU7.1/Iceland variant firmware ABI. It specializes SMU7 constants for a discrete GPU configuration and describes DPM, voltage, PCIe, power, thermal, soft-register, firmware-header, hysteresis, display, and local CAC table structures.

## Important APIs/data structures

- Variant macros define `SMU__NUM_PCIE_DPM_LEVELS`, `SMU__NUM_SCLK_DPM_STATE`, `SMU__NUM_MCLK_DPM_LEVELS`, `SMU__VARIANT__ICELAND`, `SMU__DGPU_ONLY`, and dynamic MCARB settings.
- `data_64_t` and `data_128_t` represent split high/low integer containers.
- `SMU71_PIDController` stores DPM PID parameters.
- `SMU7_LocalDpmScoreboard` tracks graphics DPM activity, PID state, sigma-delta data, clamp modes, current/target levels, residency/switch counters, calculator function pointers, FPS state, and maximum frequency.
- `SMU7_VoltageScoreboard` tracks current/highest voltage, VID offsets, phases, requests from up to 12 clients, VDDCI state, controller status, and delays.
- `SMU7_PCIeLinkSpeedScoreboard`, `SMU7_PowerScoreboard`, and `SMU7_ThermalScoreboard` describe PCIe DPM, CAC/power accounting, and thermal controller status.
- `SMU71_SoftRegisters` maps firmware soft registers for reference clocks, timer period, feature enables, vblank/train timing, handshake disables, display PHY config, activity averages, enabled DPM levels, DRAM log addresses, ULV counters, and ucode load status.
- `SMU71_Firmware_Header` extends the SMU7 header with UVD/ACP/VCE/SAMU DPM table offsets and ULV settings.
- `SMU7_HystController_Data`, `DisplayConfig`, `SMU7_Local_Cac`, and `SMU7_Local_Cac_Table` provide hysteresis, display mode, and local CAC metadata.

## Control flow

The header defines firmware-visible state rather than host functions. Host code and firmware agree on packed layouts for scoreboards, soft registers, headers, and CAC tables. DPM algorithms update scoreboard fields, voltage and PCIe controllers consume their scoreboards, and host code can inspect or initialize soft-register fields and firmware table offsets.

## Dependencies

The file uses fixed-width integer types and conditionally applies packing when `SMC_MICROCODE` is not defined. It relies on preprocessor variant macros inside the same file to select discrete-GPU fields. It also defines names that overlap with `smu7.h`, including context IDs, scratch masks, DPM direction constants, and `DisplayConfig`.

## Integration points

This header integrates with SMU7.1 hardware managers, firmware loading, DPM table construction, voltage control, PCIe link control, CAC/power accounting, thermal management, and display configuration. It supplies variant-specific `SMU__NUM_*` values that common SMU7 code can consume.

## Risks

Scoreboard structures include firmware-side function pointers in `SMU7_LocalDpmScoreboard`; host code must not assume those pointers are callable in host context. Conditional fields under `SMU__DGPU_ONLY` affect layout and must match firmware compilation. Several names overlap with common SMU7 definitions, so include order and duplicate definitions can matter. Packed ABI fields mix byte, word, dword, and function-pointer members, making structure-size validation important.

## Test/build signals

Build signals include successful compilation with and without `SMC_MICROCODE` contexts as intended, no conflicting macro redefinitions with `smu7.h`, and expected packed structure sizes. Runtime signals include firmware header parsing at `SMU71_FIRMWARE_HEADER_LOCATION`, correct DPM scoreboard updates, voltage requests from clients resolving to expected VID/phase state, thermal scoreboard thresholds behaving correctly, and CAC table dimensions matching Iceland block counts.
