# Research: sources/linux/include/linux/amd-pmf-io.h

## Purpose
This header defines the small public interface used to query AMD Platform Management Framework data, including sensor-fusion information and NPU metrics.

## Important APIs and Data Structures
`enum sfh_message_type` selects MP2 firmware query classes for human presence, ambient light, and SRA data. `enum sfh_hpd_info` represents human-presence states. `struct amd_sfh_info` returns ambient light, user presence, platform type, and laptop placement. `enum laptop_placement` names placement states such as table, lap motion, bag, or out-of-bag. `struct amd_pmf_npu_metrics` carries NPU clock, busy percentages, power, MPNPU clock, and bandwidth metrics. The exported functions are `amd_get_sfh_info()` and `amd_pmf_get_npu_data()`.

## Control Flow
The header has no inline flow. Callers allocate the output structure, choose an operation or metrics API, and the PMF implementation fills the fields or returns an error.

## Dependencies
It includes `linux/types.h` for fixed-width integer types. The implementation depends on AMD PMF/MP2 firmware plumbing and whatever driver exports the two functions.

## Integration Points
Potential consumers include platform profile, privacy, display/backlight, power policy, and NPU telemetry code that needs PMF-provided sensor or accelerator state. The header is a boundary between generic kernel clients and AMD-specific firmware communication.

## Risks
The data is firmware-derived and may be unavailable, stale, or platform-dependent. `npu_busy` has eight entries, so users must know how the PMF driver maps engines or slices. Human-presence and placement values should be treated as policy hints rather than security-grade signals.

## Test and Build Signals
Build signals come from AMD PMF-enabled configurations and clients linking against these exported functions. Runtime tests should verify error returns on unsupported systems, realistic sensor values on supported laptops, and sane NPU metric ranges under idle and load.
