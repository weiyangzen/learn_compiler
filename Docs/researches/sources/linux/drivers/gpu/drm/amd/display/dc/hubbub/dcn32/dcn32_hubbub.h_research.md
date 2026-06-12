# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn32/dcn32_hubbub.h

## Purpose
This header defines the DCN3.2 Hubbub mask/shift list and exposes the DCN32 Hubbub APIs used by resource construction and later generation reuse.

## Important APIs/Data Structures
- `HUBBUB_MASK_SH_LIST_DCN32(mask_sh)` maps fields for global timer, soft reset, watermark change control, self-refresh and pstate force controls, arbiter saturation/outstanding controls, urgency watermarks, stutter fields, VM aperture/fault fields, DET/COMPBUF fields, USR retraining fields, UCLK/FCLK pstate watermarks, request-rate limit, clock gate controls, SDPIF config, memory power mode, and MALL status.
- Declared APIs include watermark class programming, USR force control, watermark propagation, init, DET and COMPBUF programming, constructor, request-limit programming, and MALL state readout.

## Control Flow
This header has no runtime control flow. Its mask-list macro is expanded when register metadata is built, while the declared functions are implemented in `dcn32_hubbub.c` and reused by DCN35/DCN42.

## Dependencies
- Includes `dcn21/dcn21_hubbub.h`.
- Depends on common register-helper macros and generated register field names.
- Exposes APIs that operate on `struct hubbub`, `struct dcn20_hubbub`, `union dcn_watermark_set`, and `struct dc_context`.

## Integration Points
- DCN35 and DCN42 include this header and reuse several DCN32 helper functions.
- The MALL fields connect Hubbub to memory access logic that needs to know whether MALL prefetch is complete and active.
- Request-rate and USR retraining hooks integrate with power and bandwidth management.

## Risks
- Because the macro is broad, a stale field name can break multiple generations that inherit this list.
- Some fields are shared with earlier generations but others are DCN32-specific; reuse must be checked against the target ASIC's register map.
- Missing `CONFIG_ERROR` in this mask list would affect COMPBUF validation if expected by implementation code.

## Test/Build Signals
- Register metadata compilation is the main build signal.
- Runtime signals include successful DET/COMPBUF updates, USR watermark programming, MALL status reads, and request-rate limit programming.
