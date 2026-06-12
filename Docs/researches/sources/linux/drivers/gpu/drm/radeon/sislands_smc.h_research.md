# Research: sources/linux/drivers/gpu/drm/radeon/sislands_smc.h

## Purpose

`sislands_smc.h` defines the Southern Islands SMC firmware ABI used by Radeon power management. It describes packed state tables, performance levels, voltage masks, fan and CAC tables, memory-controller register tables, DTE/PAPM structures, firmware-header offsets, and the exported SMC control helpers used to load firmware and exchange messages with the SI SMC.

## Important APIs/Data Structures

- `PP_SIslands_Dpm2PerfLevel`, `PP_SIslands_DPM2Status`, and `PP_SIslands_DPM2Parameters` describe power containment and DPM2 tuning/status data.
- `SISLANDS_SMC_SCLK_VALUE`, `SISLANDS_SMC_MCLK_VALUE`, and `SISLANDS_SMC_VOLTAGE_VALUE` hold firmware-ready clock and voltage programming values.
- `SISLANDS_SMC_HW_PERFORMANCE_LEVEL`, `SISLANDS_SMC_SWSTATE`, `SISLANDS_SMC_SWSTATE_SINGLE`, and `SISLANDS_SMC_STATETABLE` form the main SMC state-table ABI.
- `PP_SIslands_FanTable`, `PP_SIslands_CacConfig`, `SMC_SIslands_MCRegisters`, `SMC_SIslands_MCArbDramTimingRegisters`, `SMC_SISLANDS_SPLL_DIV_TABLE`, and `Smc_SIslands_DTE_Configuration` cover fan control, CAC leakage modeling, memory timing, SPLL divider lookup, and digital thermal estimation.
- Exported helpers include `si_copy_bytes_to_smc()`, `si_start_smc()`, `si_reset_smc()`, `si_send_msg_to_smc()`, `si_wait_for_smc_inactive()`, `si_load_smc_ucode()`, and SMC SRAM dword read/write helpers.

## Control Flow

The header itself only defines ABI data and function prototypes. The intended flow is that SI DPM code builds packed host-side copies of these structures, converts values to firmware byte order where required, uploads them to SMC SRAM at offsets read from the firmware header, starts or resumes the SMC, then sends `PPSMC_Msg` commands through the SMC messaging helpers. Firmware status and power-limit paths read or write the same SRAM tables.

## Dependencies

The file includes `ppsmc.h` for `PPSMC_Result` and `PPSMC_Msg`, and references `struct radeon_device`. It uses fixed-width integer types and `#pragma pack(push, 1)` because these structures must match firmware layouts exactly. Users depend on SI register definitions and SMC SRAM access routines implemented outside this header.

## Integration Points

- SI DPM state construction uploads `SISLANDS_SMC_STATETABLE` and per-level clock/voltage data.
- Fan, CAC, DTE, PAPM, memory timing, and SPLL code share the firmware-header offsets defined here.
- Memory-controller dynamic timing code consumes the MC register and MC arb timing table layouts.
- SMC firmware load/start/reset/message paths use the exported SI SMC helper prototypes.

## Risks

- Packed layout drift or field-size changes break firmware compatibility.
- Flexible-array `SISLANDS_SMC_SWSTATE` and embedded `driverState` require careful allocation and offset handling.
- SMC SRAM offsets are raw firmware ABI offsets; using the wrong header location or field offset writes tables to the wrong firmware region.
- Endianness conversion is caller-managed, so unconverted multi-byte fields can produce invalid SMC behavior.

## Test/Build Signals

- Compile coverage validates structure names, constants, and helper prototypes against SI DPM and SMC implementation code.
- Runtime signals include successful SMC firmware loading, state-table upload, SMC message acknowledgments, fan/CAC setup, DPM state switching, and memory-clock transitions.
- Failures tend to appear as SMC message timeouts, invalid firmware table offsets, disabled power containment, fan misbehavior, or memory timing errors during DPM transitions.
