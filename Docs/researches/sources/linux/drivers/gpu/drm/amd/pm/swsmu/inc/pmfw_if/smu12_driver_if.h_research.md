# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu12_driver_if.h

## Purpose
- Defines the SMU12 firmware interface tables for AMD APU power management.
- Provides a small ABI surface for watermarks, custom DPM coefficients, DPM clocks, runtime metrics, workload policy, throttler status, and table-transfer IDs.
- Declares `SMU12_DRIVER_IF_VERSION` as `14`, with comments requiring version increments whenever table structures change.

## Important APIs/Data Structures
- `FloatInIntFormat_t`, `DpmActivityMonitorCoeffExt_t`, and `CustomDpmSettings_t` describe fixed-point control coefficients for per-domain DPM activity monitors.
- `WatermarkRowGeneric_t`, `WM_CLOCK_e`, and `Watermarks_t` define four watermark ranges for SOC and DCF clocks, including p-state-change and retraining classifications.
- `DpmClock_t` and `DpmClocks_t` report frequency/voltage pairs for DCF, SOC, FCLK, MEMCLK, VCLK, and DCLK domains along with the number of enabled DPM levels.
- `CLOCK_IDs_e` gives the indexing contract for the metrics table's `ClockFrequency[CLOCK_COUNT]` array.
- `SmuMetrics_t` reports clock frequencies, average clocks/activity, voltage/current/power rails, fan PWM, socket/APU/dGPU power, CPU core and L3 telemetry, temperatures, throttler status, STAPM limits, and TDC/EDC values.
- `TABLE_*`, `WORKLOAD_PPLIB_*`, and `THROTTLER_STATUS_BIT_*` are the firmware message arguments and decoded status bits.

## Control Flow
- The header is declarative; runtime control is implemented by callers that transfer these tables to and from PMFW.
- Driver discovery reads `TABLE_DPMCLOCKS` and decodes `DpmClocks_t` to expose supported clock levels.
- Display programming writes `TABLE_WATERMARKS` for DCF/SOC watermark ranges.
- Runtime monitoring reads `TABLE_SMU_METRICS` and uses `CLOCK_IDs_e` plus explicit average fields to present sensors and power limits.
- Custom policy tuning writes `TABLE_CUSTOM_DPM`, and workload selection uses the `WORKLOAD_PPLIB_*` bit assignments.

## Dependencies
- Depends on fixed-width integer types supplied by the includer.
- Depends on the SMU12 PMFW table ABI matching the declared field order, array sizes, and version number.
- The surrounding AMDGPU APU-specific code supplies message transfer, policy selection, and sensor conversion.

## Integration Points
- Integrated with AMDGPU `swsmu` SMU12 code for clock-level reporting, power sensors, fan/power readings, display watermarks, and custom DPM controls.
- `TABLE_BIOS_IF`, `TABLE_MOMENTARY_PM`, and `TABLE_MODERN_STDBY` reserve interfaces for BIOS/tools in addition to normal driver tables.
- `CLOCK_IDs_e` links firmware's metrics array to named hardware domains such as SMNCLK, SOCCLK, VCLK, DISPCLK, DCFCLK, FCLK, UMCCLK, and GFXCLK.

## Risks
- `CurrentSocketPower`, STAPM, APU, and dGPU power fields are documented in watts in this header, while related headers sometimes use milliwatts; unit confusion is likely when sharing conversion code across ASICs.
- Throttler bits are an ABI contract and must not be borrowed from SMU11 or SMU13 headers with different meanings.
- DPM clock arrays contain `DpmClock_t` frequency/voltage pairs rather than the plain frequency arrays used by some neighboring APU headers.
- The file does not include its own type definitions for `uint*_t`; inclusion order must ensure primitive types are available.

## Test/Build Signals
- Build success verifies that SMU12 code still compiles against the expected struct and macro names.
- Runtime checks should verify DPM level reads, metrics decode, throttler status reporting, display watermark transfer, modern-standby table access, and workload profile selection.
- Plausible sensor units and array bounds are the strongest validation signals because ABI mismatches often compile successfully.
