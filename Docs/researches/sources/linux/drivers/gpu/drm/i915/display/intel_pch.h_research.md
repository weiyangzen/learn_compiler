# Research: sources/linux/drivers/gpu/drm/i915/display/intel_pch.h

## Purpose
This header defines Intel PCH types, compatibility macros, and the public PCH detection/clock-gating APIs.

## Important APIs/Data Structures
The central data structure is `enum intel_pch`, including real PCH generations from `PCH_IBX` through `PCH_ADP`, `PCH_NOP`, `PCH_NONE`, and fake PCH values for DG1/DG2/MTL/LNL. Macros such as `INTEL_PCH_TYPE()`, `HAS_PCH_LPT()`, and `HAS_PCH_SPLIT()` classify display behavior. It declares `intel_pch_detect()` and `intel_pch_init_clock_gating()`.

## Control Flow
No runtime flow exists in the header. Macro expansion provides fast type checks in display paths.

## Dependencies
Only `struct intel_display` is forward declared. The macros require `struct intel_display` to contain `pch_type`.

## Integration Points
Almost every south-display path uses these macros to select registers and enable sequences. The enum's compatibility ordering is documented as important for future additions.

## Risks
Adding a new PCH at the wrong enum location can imply incorrect compatibility. Macro users may conflate `PCH_NOP`, `PCH_NONE`, and fake PCHs unless they check the intended macro.

## Test/Build Signals
Build signals are macro use across display modules. Runtime behavior is validated through `intel_pch.c` detection and downstream PCH-specific display paths.
