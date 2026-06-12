# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_ads.h

## Purpose
This header declares the public GuC ADS lifecycle, policy, and engine-usage accessors.

## Important APIs/Data Structures
It forward declares `struct intel_guc`, `struct drm_printer`, and `struct intel_engine_cs`, then exposes ADS create/destroy/init-late/reset, policy info printing, engine usage record mapping, and engine usage base offset.

## Control Flow
The header contains no executable flow. Its declarations are implemented in `intel_guc_ads.c` and used by GuC core/status code.

## Dependencies
It depends on `u32` and `struct iosys_map` being available from included contexts; implementation dependencies remain in the `.c` file.

## Integration Points
`intel_guc.c` calls lifecycle and policy functions, while engine accounting code can map per-engine usage records through this interface.

## Risks
Callers must only use record maps after ADS creation and before ADS destruction. Late init must be invoked once engine default states are available for golden context population.

## Test/Build Signals
Build success confirms declaration/implementation consistency. Runtime signals are ADS creation, reset, policy update, and engine usage access behavior.
