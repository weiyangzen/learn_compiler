# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/hardwaremanager.h

## Purpose
This header defines the generic PowerPlay hardware-manager capability model, fan information, clock/performance structures, platform descriptor, helper macros for platform capability bitsets, and the public `phm_*` wrapper functions that dispatch into ASIC-specific hwmgr callbacks.

## Important APIs/Data Structures
- `struct phm_fan_speed_info` describes percent/RPM fan-control support and bounds.
- `enum phm_platform_caps` is the central capability namespace used by backends to advertise PowerPlay, DPM, fan, thermal, BACO, OD, voltage, display, and ASIC-specific support.
- `PHM_MAX_NUM_CAPS_ULONG_ENTRIES` sizes the platform capability bitset.
- `phm_cap_set()`, `phm_cap_unset()`, `phm_cap_enabled()`, and `PP_CAP(c)` manipulate/test capability bits.
- `struct phm_platform_descriptor` stores caps plus platform clock steps, TDP/power budget, OD voltage limits, hardware level counts, and TDP/VID adjustment state.
- `struct PP_Clocks`, `struct pp_clock_info`, `struct phm_clocks`, `struct phm_odn_clock_levels`, and `struct PHM_PerformanceLevel` describe clock and OD data exchanged with callers.
- `phm_*` externs provide generic entry points for ASIC setup, DPM enable/disable, power state changes, display config changes, thermal control, clock queries, watermarks, and display voltage requests.

## Control Flow
The header has only inline bit operations. Runtime control flow is in the `phm_*` implementations outside this file: generic PowerPlay code calls those wrappers, and wrappers typically call the function pointers installed by ASIC backends such as `vega20_hwmgr_funcs`.

## Dependencies
It forward-declares core PowerPlay types and depends on external definitions for AMD clock/display/thermal types used in prototypes. Consumers must include this header in contexts where fixed-width integers and `bool` are available.

## Integration Points
For the Vega20 subset, this header is used heavily to set and query `hwmgr->platform_descriptor.platformCaps`, publish fan speed capabilities, expose clock levels with latency, and connect generic PowerPlay calls to Vega20-specific callbacks. `PP_CAP(c)` is a common branch condition in the Vega20 hwmgr, thermal, and powertune paths.

## Risks
- Capability enum values are bit positions; reordering them changes serialized meaning in platform caps.
- The large shared enum mixes many ASIC generations, so backends must set only capabilities they actually support.
- `PP_CAP(c)` assumes a local variable named `hwmgr`, making it convenient but context-sensitive.
- Some structs expose fixed array sizes for variable data, so count validation is required in consumers.

## Test/Build Signals
Build signals include successful compilation of all hwmgr backends against the capability enum and `phm_*` prototypes. Runtime signals include correct platform capability gating, generic PowerPlay wrapper calls reaching Vega20 callbacks, fan capability reporting, display configuration updates, and DPM/thermal lifecycle callbacks executing in the expected order.
