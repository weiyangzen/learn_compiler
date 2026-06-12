# Research: sources/linux/drivers/gpu/drm/panfrost/panfrost_features.h

## Purpose
This header defines static hardware feature bits for supported Mali Midgard and Bifrost GPU models. It gives the GPU probing code model-specific capability masks that complement register-discovered feature values.

## Important APIs/Data Structures
`enum panfrost_hw_feature` names driver-relevant feature bits such as job-chain disambiguation, flush reduction, protected mode, coherency register, AArch64 MMU, TLS hashing, IDVS group size, clean-only safety, and extended L2 MMU config. Macros such as `hw_features_t600`, `hw_features_g52`, and `hw_features_g57` define per-model bitmasks. The inline `panfrost_has_hw_feature()` tests a feature bit in `pfdev->features.hw_features`.

## Control Flow
There is no runtime control flow in the header. `panfrost_gpu.c` selects a model entry after reading GPU ID/revision, converts the selected bitmask into `pfdev->features.hw_features`, and later code queries individual bits to decide register programming, scheduling behavior, MMU format support, and flush handling.

## Dependencies
The header depends on Linux bit operations and `panfrost_device.h` for the device structure. It is tightly coupled to the feature bitmap stored in `struct panfrost_features`.

## Integration Points
`panfrost_gpu.c`, `panfrost_job.c`, and `panfrost_mmu.c` use `panfrost_has_hw_feature()` to gate quirks and capabilities. The macros are also consumed indirectly by the `GPU_MODEL()` table in GPU initialization.

## Risks
Incorrect feature masks can enable unsupported hardware paths or disable required workarounds. Some features affect ABI-visible behavior, such as selected coherency and timestamp/flush behavior. Feature definitions must remain within the bitmap size used by `struct panfrost_features`.

## Test/Build Signals
Build signals include successful compilation of model tables that reference every `hw_features_*` macro. Runtime signals include expected feature bitmap logs during probe, correct job credit limit for job-chain disambiguation, correct MMU format selection, and successful operation on each supported GPU model family.
