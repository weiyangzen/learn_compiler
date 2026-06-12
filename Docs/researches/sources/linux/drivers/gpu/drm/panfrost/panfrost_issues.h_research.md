# Research: sources/linux/drivers/gpu/drm/panfrost/panfrost_issues.h

## Purpose
This header defines driver-relevant Mali hardware issue bits and per-model/per-revision issue masks. The rest of the driver uses these masks to enable workarounds or reset behavior for known errata.

## Important APIs/Data Structures
`enum panfrost_hw_issue` names supported errata and implementation quirks, from MMU/cache/job-manager hazards to model-specific workarounds. Macros such as `hw_issues_t600`, `hw_issues_t760_r0p0`, `hw_issues_g57`, and `hw_issues_all` define bitmasks used by model matching. The inline `panfrost_has_hw_issue()` tests `pfdev->features.hw_issues`.

## Control Flow
There is no executable control flow in the header. `panfrost_gpu.c` combines `hw_issues_all`, model-level masks, and revision-level masks during GPU feature probing. Later code checks individual issues to adjust shader/tiler/JM config, choose reset behavior, and select job scheduling safeguards.

## Dependencies
The header depends on Linux bit operations and `panfrost_device.h` for access to the feature bitmap. It is coupled to the `gpu_models` table that references the named issue macros.

## Integration Points
`panfrost_gpu.c` uses the issue masks for quirk initialization and model logs. `panfrost_job.c` uses issue checks for scheduling/reset behavior. `panfrost_device.c` uses `HW_ISSUE_TTRX_3076` to decide whether a job bus fault needs a full reset.

## Risks
Incorrect issue masks can either miss required workarounds or apply harmful ones to unaffected hardware. The enum and bitmask width must remain within the allocated `hw_issues` bitmap. Comments indicate the list is intentionally incomplete, so new hardware support must audit which issues are actually relevant to driver behavior.

## Test/Build Signals
Build signals include successful expansion of all issue macros referenced by model tables. Runtime signals include expected issues logged during probe and fault/reset behavior matching known affected GPUs, especially T760/T8xx tiler quirks and G57 bus-fault reset handling.
