# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.h

## Purpose
This header declares the public MMHUB 9.4 function table and RAS block object.

## Important APIs/Data Structures
It exposes `extern const struct amdgpu_mmhub_funcs mmhub_v9_4_funcs;` and `extern struct amdgpu_mmhub_ras mmhub_v9_4_ras;`.

## Control Flow
The header has no executable flow. The include guard prevents duplicate declarations.

## Dependencies
Consumers must have declarations for `struct amdgpu_mmhub_funcs` and `struct amdgpu_mmhub_ras`, typically through AMDGPU MMHUB/RAS core headers.

## Integration Points
ASIC setup uses `mmhub_v9_4_funcs` for MMHUB callbacks. RAS initialization can register `mmhub_v9_4_ras` to connect MMHUB 9.4 error-count/status operations.

## Risks
Unlike the newer minimal MMHUB headers, this one also exposes mutable RAS block storage; consumers should treat ownership carefully. Missing implementation linkage will break both MMHUB and RAS references.

## Test/Build Signals
Successful compile and link of MMHUB and RAS setup code referencing these externs are the primary signals. Runtime validation is provided by MMHUB 9.4 init and RAS query/reset paths.
