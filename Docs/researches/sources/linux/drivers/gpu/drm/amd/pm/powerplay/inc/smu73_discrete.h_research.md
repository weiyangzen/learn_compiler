# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu73_discrete.h

## Purpose
This header defines the packed discrete SMU73 SMC table layout. It specializes `smu73.h` with generation-specific graphics, memory, PCIe, ACPI, ULV, multimedia clock, DPM, fan, fuse, BAPM, logging, CAC, and PM status structures, including additional thermal sensor and Gemini multi-GPU fields.

## Important APIs/Data Structures
`SMU73_Discrete_DpmTable` is the primary table and includes PID controllers, SMIO/VR setup, DPM level arrays, boot levels, voltage and thermal timing, PPM/TDP thresholds, FPS thresholds, extended temperature limits, fan gains, I2C addresses/lines, Gemini aperture fields, DTE coefficients, clock stretcher state, and CKS tables. Other important structures are `SMU73_Discrete_GraphicsLevel`, `SMU73_Discrete_MemoryLevel`, `SMU73_Discrete_MCArbDramTimingTable`, `SMU73_Discrete_FanTable`, `SMU7_MclkDpmScoreboard`, `SMU7_BapmScoreboard`, `SMU73_Discrete_PmFuses`, and `SMU7_Discrete_Pm_Status_Table`.

## Control Flow
The header encodes firmware state machines as data. Driver-provided DPM tables describe allowed levels and thresholds; firmware updates DPM, voltage, memory, ULV, VDDGFX, TDC, package power, and BAPM scoreboards as it applies policy.

## Dependencies
It includes `smu73.h`, depends on SMU73 limits and packed `SMU_VoltageLevel`, and uses AVFS/clock-stretcher types from that header. It unconditionally pushes 1-byte packing. Conditional definitions are minimal, so the intended include context must already be SMU73-only.

## Integration Points
Integration points include SCLK/MCLK/PCIe/UVD/VCE/ACP/SAMU DPM tables, voltage rails through SMIO and `VRConfig`, memory arbitration timing, fan and thermal sensor inputs, Gemini multi-GPU aperture configuration, CAC collection, and firmware PM status logging.

## Risks
This header uses generic `SMIO_*`, `SMU7_*`, and CAC table names that conflict with neighboring generation headers. `SMU73_Discrete_MemoryLevel` is smaller than older memory-level structures, so code must not assume SMU71/72 memory register fields exist. Extended thermal and Gemini fields are layout-sensitive. Comments mark CAC constants as needing updates, indicating calibration uncertainty.

## Test/Build Signals
Build should confirm all SMU73 maximum constants and AVFS types resolve. Runtime signals include successful DPM table upload, correct extended thermal sensor reporting, functional memory switching, valid Gemini fields when applicable, and sane PM status arrays sized by `SMU73_THERMAL_INPUT_LOOP_COUNT`.
