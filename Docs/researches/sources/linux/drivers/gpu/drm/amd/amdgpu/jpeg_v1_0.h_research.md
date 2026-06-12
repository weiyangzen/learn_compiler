# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v1_0.h

## Purpose
This header exposes the JPEG v1.0 entry points and parser register constants needed by the companion implementation and higher-level VCN/JPEG code.

## Important APIs/Data Structures
- `jpeg_v1_0_early_init()`, `jpeg_v1_0_sw_init()`, `jpeg_v1_0_sw_fini()`, and `jpeg_v1_0_start()` are the public v1.0 lifecycle functions.
- `JPEG_V1_REG_RANGE_START` and `JPEG_V1_REG_RANGE_END` define the broad register range accepted by the v1 command stream parser.
- The `JPEG_V1_LMI_*`, `JPEG_V1_REG_CTX_*`, and `JPEG_V1_REG_SOFT_RESET` constants define additional parser-allowed registers outside the broad range.

## Control Flow
The header has no runtime logic. It shapes control flow by exposing lifecycle hooks that are called by the owning VCN/JPEG IP setup and by providing constants consumed by `jpeg_v1_dec_ring_parse_cs()` to validate submitted packet streams.

## Dependencies
The prototypes reference `struct amdgpu_ip_block` and `struct amdgpu_device`, which are supplied by amdgpu core headers before or alongside this include. The constants are hardware register addresses used with JPEG PACKETJ command parsing.

## Integration Points
The exported lifecycle hooks allow non-static integration from other VCN 1.0 files. The parser constants are a contract between userspace-accepted JPEG packet formats and the kernel validation logic in the `.c` file.

## Risks
Because these constants govern command submission validation, adding legitimate JPEG commands without updating the allowed set can break workloads, while overly broad constants can permit unsafe register writes. The raw numeric values must remain synchronized with the v1 JPEG register map.

## Test/Build Signals
Build success confirms the prototypes match the implementation. Runtime test signals are parser behavior: legal JPEG v1 command streams pass, illegal register writes fail with `-EINVAL`, and `jpeg_v1_0_start()` is callable by the owning IP path.
