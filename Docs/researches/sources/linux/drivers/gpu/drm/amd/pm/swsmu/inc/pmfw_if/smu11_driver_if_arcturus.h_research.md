# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu11_driver_if_arcturus.h

## Purpose

`smu11_driver_if_arcturus.h` defines the Arcturus SMU11 driver-to-firmware table ABI. It describes feature bits, clock domains, throttler bits, workload bits, I2C request formats, power/voltage/temperature enums, the packed `PPTable_t`, runtime configuration tables, metrics tables, AVFS tables, activity monitor coefficients, and table transfer IDs.

## Important APIs and Data Structures

- Version and sizing macros include `PPTABLE_ARCTURUS_SMU_VERSION`, DPM level counts for GFXCLK, VCLK, DCLK, MP0CLK, SOCCLK, UCLK, FCLK, XGMI, and maximum level macros.
- Feature bits define DPM, deep sleep, GFX ULV, VCN, clock gating, throttling, fan, thermal, out-of-band monitoring, temperature-dependent VMIN, and per-part VMIN capabilities.
- I2C support is modeled by `I2cControllerConfig_t`, `SwI2cCmd_t`, and `SwI2cRequest_t`, plus controller port/name/throttler/protocol/speed/command enums.
- Mathematical coefficient structs `QuadraticInt_t`, `LinearInt_t`, and `DroopInt_t` encode firmware curves in integer-held IEEE float format.
- `PPTable_t` is the central packed power-play table. It includes feature enablement, power/current/temperature limits, throttler controls, ULV, voltage limits and loadline values, DPM descriptors and frequency tables, fan control, AVFS/BTC curves, XGMI settings, advanced options, OOB power settings, board parameters, telemetry calibration, GPIOs, spread spectrum, I2C controllers, memory channel masks, XGMI training, board voltage coefficients, and MMHUB padding.
- `DriverSmuConfig_t`, `SmuMetrics_t`, `AvfsDebugTable_t`, `AvfsFuseOverride_t`, and `DpmActivityMonitorCoeffInt_t` define secondary transferred tables.
- `TABLE_*` macros define Arcturus table IDs for PPTABLE, AVFS, PMSTATUSLOG, SMU metrics, DriverSmuConfig, OverDrive, WAFL/XGMI topology, I2C commands, and activity monitor coefficients.

## Control Flow

This header is declarative. Backend code fills or parses these structures, places them in the driver table buffer, and uses SMC transfer messages to move table contents between host memory and PMFW. The packed `PPTable_t` layout controls firmware configuration at load time, while metrics and debug tables are pulled from firmware during runtime queries.

Feature and workload bit definitions feed backend feature masks and workload maps. I2C request structures provide the table payload for firmware-executed I2C transactions. Table transfer IDs are used with PMFW transfer commands to select which structure is being uploaded or downloaded.

## Dependencies

The file uses fixed-width integer types, `float` fields in AVFS debug data, and packed structure layout. It is paired with Arcturus SMC message IDs from `arcturus_ppsmc.h` and the common table/mapping concepts in `amdgpu_smu.h`.

## Integration Points

The Arcturus backend consumes this ABI when initializing SMU tables, setting allowed features, building DPM tables, reading metrics, managing XGMI, sending I2C commands, and transferring PP/AVFS/metrics/config tables. Common code in `amdgpu_smu.c` allocates and transfers table buffers, while the backend assigns exact sizes and IDs from this header.

## Risks

The packed table layout is firmware ABI; field insertion, removal, type changes, or padding changes require coordinated interface version updates. Many values use unit conventions in comments, such as MHz, mV Q2, amps, Celsius, and Q-format fixed point. Misinterpreting units can produce unsafe voltage, thermal, fan, or power behavior.

Feature bits and throttler bits are ASIC-specific and must be mapped correctly to common SMU feature enums. Several arrays are sized by macros; backend code must not assume Navi sizes or clock domains. MMHUB padding fields are explicitly reserved for firmware/internal use and should not be repurposed.

## Test and Build Signals

Compile signals include successful Arcturus backend table-size initialization and no struct layout reference errors. Runtime signals include valid PP table upload, metrics downloads with plausible clocks/temperatures/power, correct feature-mask reporting, working XGMI DPM/pstate handling, I2C table transfers, thermal throttler status reporting, and no firmware table-transfer failure status.
