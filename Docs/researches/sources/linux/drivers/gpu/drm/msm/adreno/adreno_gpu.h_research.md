# Research: sources/linux/drivers/gpu/drm/msm/adreno/adreno_gpu.h

## Purpose
`adreno_gpu.h` is the common Adreno GPU interface contract for the MSM DRM driver. It defines firmware slots, Adreno family taxonomy, quirk bits, GPU metadata, platform configuration, common `struct adreno_gpu` state, generation callback hooks, identification helpers, exported common functions, and ringbuffer packet/protection helpers used by generation-specific GPU implementations.

## Important APIs and Data Structures
Important types include `enum adreno_family`, `struct adreno_gpu_funcs`, `struct adreno_info`, `struct adreno_gpulist`, `struct adreno_speedbin`, `struct adreno_protect`, `struct adreno_reglist_list`, `struct adreno_reglist_pipe_list`, `struct adreno_gpu`, `struct adreno_ocmem`, and `struct adreno_platform_config`. Macros such as `ADRENO_CHIP_IDS`, `ADRENO_SPEEDBINS`, `DECLARE_ADRENO_GPULIST`, `DECLARE_ADRENO_PROTECT`, `DECLARE_ADRENO_REGLIST_LIST`, and `DECLARE_ADRENO_REGLIST_PIPE_LIST` standardize static catalog declarations. Inline helpers identify specific revisions or families, including A2xx through A8xx checks and synthetic-family checks such as `adreno_is_a610_family()`, `adreno_is_a740_family()`, and `adreno_is_a8xx()`.

## Control Flow
The header itself has no executable probe path, but it shapes call flow by embedding `struct msm_gpu` as `adreno_gpu.base`, then exposing `to_adreno_gpu()` for conversion from generic MSM code to Adreno-specific state. Generation-specific drivers populate `struct adreno_info` and `struct adreno_gpu_funcs`; common code then uses those callbacks for timestamp reads, bus halt, MMU fault handling, GX power status, and AQE detection. Ringbuffer writers call `OUT_PKT0()`, `OUT_PKT2()`, `OUT_PKT3()`, `OUT_PKT4()`, and `OUT_PKT7()`, which reserve space with `adreno_wait_ring()` before emitting PM4 packets.

## Dependencies
The header depends on Linux firmware and polling headers, Qualcomm UBWC configuration data, `msm_gpu.h`, and generated Adreno XML register/packet headers. Its exported prototypes are implemented by `adreno_gpu.c` and consumed by generation-specific files in the same driver subtree.

## Integration Points
`struct adreno_info` is the bridge from device matching/catalog data into runtime behavior: it carries chip IDs, family, revision, firmware names, GMEM size, quirks, zap firmware, inactive autosuspend period, A6xx-specific info, speedbin mappings, and preemption record sizing. `struct adreno_gpu` adds firmware handles, UBWC config, register offsets, GMU wrapper state, ray-tracing capability, and UCHE trap base on top of generic `msm_gpu`. The packet helper macros integrate directly with command submission paths that build CP command streams.

## Risks
Identity helpers mix `revn` checks and first-chip-id checks; using the wrong helper can misclassify derivatives or marketing aliases. Quirk bits alter address-space size, preemption, IFPC, APRIV, cached coherent behavior, and soft-fuse handling, so catalog mistakes propagate broadly. Packet helpers assume the caller supplies valid counts and opcodes; incorrect packet size calculations can corrupt ringbuffer command streams. The `ADRENO_PROTECT_RDONLY` macro appears structurally sensitive because protection bit composition must exactly match hardware encoding.

## Test and Build Signals
Build signals include successful compilation of all generation-specific Adreno files that include this header and no duplicate enum/helper conflicts when new GPU families are added. Runtime validation should cover correct chip-id reporting, firmware slot selection, ring packet emission for pre-A6xx and newer PM4 formats, protected-register setup, UBWC parameter reporting, and family helper behavior on each listed `adreno_info` catalog entry.
