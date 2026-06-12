# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_fw.h

## Purpose
`intel_guc_fw.h` declares the GuC firmware upload API.

## Important APIs/Data Structures
The header forward-declares `struct intel_guc` and exports `int intel_guc_fw_upload(struct intel_guc *guc)`.

## Control Flow
There is no runtime flow in the header. It exposes the firmware-load operation used by UC hardware initialization, resume, and reset paths.

## Dependencies
The header avoids including GuC internals and only requires callers to know the `intel_guc` type.

## Integration Points
The implementation prepares hardware registers, uploads the firmware image, waits for GuC readiness, and updates UC firmware status.

## Risks
The simple API hides many hardware preconditions: firmware must already be fetched, GuC WOPCM/GGTT setup must be valid, and the caller must handle a negative errno by disabling or retrying GuC-dependent features.

## Test/Build Signals
Compilation checks the function declaration against the implementation and UC init callers. Runtime validation is driven by GuC load status and subsequent ability to initialize CT/log/submission paths.
