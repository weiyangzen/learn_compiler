# Research: sources/linux/drivers/gpu/drm/vc4/vc4_validate.c

## Purpose
Validates user-submitted VC4 binning command lists and shader records before the GPU reads them. Because VC4 lacks an IOMMU, this file whitelists packets, relocates BO references to DMA addresses, bounds-checks vertex/index/texture/uniform accesses, and prepares validated command/shader/uniform streams.

## Important APIs/Data Structures
- `vc4_use_bo()` and `vc4_use_handle()`: map submitted BO indices to GEM DMA objects while rejecting shader BO misuse.
- Texture helpers: `utile_width()`, `utile_height()`, `size_is_lt()`, and public `vc4_check_tex_size()`.
- Packet validators: `validate_flush()`, `validate_start_tile_binning()`, `validate_increment_semaphore()`, `validate_indexed_prim_list()`, `validate_gl_array_primitive()`, `validate_gl_shader_state()`, `validate_tile_binning_config()`, `validate_gem_handles()`.
- `cmd_info[]`: packet whitelist with fixed lengths and optional validator callbacks.
- Public validation APIs: `vc4_validate_bin_cl()` and `vc4_validate_shader_recs()`.
- Shader relocation helpers: `reloc_tex()` and `validate_gl_shader_rec()`.

## Control Flow
`vc4_validate_bin_cl()` walks the untrusted bin CL, rejects unknown or disallowed packets, checks packet bounds, copies validated hardware packets, runs packet-specific validation/relocation, omits `VC4_PACKET_GEM_HANDLES`, and records `ct0ea`. It then enforces required start-binning, increment-semaphore, and flush packets. Shader validation iterates collected shader-state records, consumes handle relocation headers, copies shader records, validates shader BOs and uniform streams, relocates texture descriptors and uniforms, checks vertex attribute BO bounds against maximum primitive indices, and writes DMA addresses into the validated stream.

## Dependencies
- VC4 UAPI submit structures from `uapi/drm/vc4_drm.h`.
- Local `vc4_drv.h` for `vc4_exec_info`, shader metadata, BO structures, job state, and binner slot APIs.
- `vc4_packet.h` for packet constants and texture/render field definitions.
- DRM GEM DMA object sizes and DMA addresses.

## Integration Points
- Submit ioctl code provides `vc4_exec_info` buffers and calls bin CL and shader-record validation before queueing work.
- `vc4_render_cl.c` reuses `vc4_use_bo()` and `vc4_check_tex_size()` for kernel-generated RCL surface validation.
- `vc4_v3d_get_bin_slot()` is called while validating tile binning config to reserve binner memory and patch addresses.
- Validated shader metadata produced elsewhere is consumed through `vc4_bo->validated_shader`.

## Risks
- This is a security boundary; overflow checks, handle bounds, shader/texture validation, and packet whitelist completeness are critical.
- Shader records and uniforms advance multiple untrusted/validated pointers, so size accounting must stay exact.
- Texture mipmap and cube-map checks must account for tiled/LT layouts and offsets before replacing descriptors with DMA addresses.
- The source snapshot shows a duplicated assignment in `validate_increment_semaphore()` and duplicated comment text; harmless but maintenance noise.

## Test/Build Signals
- Build validates shared packet definitions and shader metadata contracts.
- Negative tests should cover bad packet IDs/lengths, missing required CL terminators, invalid BO indices, shader BO misuse, index/vertex overflows, texture bounds overflows, unsupported texture formats, and binner allocation failure.
- Runtime `DRM_DEBUG`/`DRM_INFO` messages identify the rejected packet or texture descriptor fields.
