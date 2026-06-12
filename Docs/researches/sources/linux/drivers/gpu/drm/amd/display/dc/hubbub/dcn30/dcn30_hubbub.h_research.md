# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn30/dcn30_hubbub.h

## Purpose
This header defines the DCN 3.0 Hubbub register and mask/shift list macros plus the public DCN3 Hubbub helper prototypes. It is the shared base for later DCN3-family Hubbub implementations that need DCN2.x infrastructure plus DCN3 urgency, VM, and watermark fields.

## Important APIs/Data Structures
- `HUBBUB_REG_LIST_DCN3AG(id)` and `HUBBUB_MASK_SH_LIST_DCN3AG(mask_sh)` alias the DCN2.1 lists for AG-style variants.
- `HUBBUB_REG_LIST_DCN30(id)` extends common DCN2.0 and SR watermark registers with fractional urgent bandwidth and trip-to-memory registers for watermark sets A-D.
- `HUBBUB_MASK_SH_LIST_DCN30(mask_sh)` exposes fields for global timer refdiv, framebuffer/AGP VM apertures, urgent bandwidth, trip-to-memory, VM-row watermarks, VM fault state, and interrupt status.
- Public prototypes include `hubbub3_construct`, `hubbub3_init_dchub_sys_ctx`, `hubbub3_dcc_support_swizzle`, DCC capability helpers, watermark programming, pstate control, watermark initialization, and register-state readout.

## Control Flow
This file has no executable control flow. Its macros are expanded by ASIC resource code to build `dcn_hubbub_registers`, `dcn_hubbub_shift`, and `dcn_hubbub_mask` tables. Its prototypes are consumed by generation-specific `.c` files that install DCN3 function-table callbacks.

## Dependencies
- Includes `dcn21/dcn21_hubbub.h`, inheriting base `struct hubbub`, `struct dcn20_hubbub`, VMID, watermark, DCC, register-list, and mask-list definitions.
- Depends on register helper macro conventions such as `SR`, `HUBBUB_SF`, `HUBBUB_REG_LIST_DCN20_COMMON`, `HUBBUB_SR_WATERMARK_REG_LIST`, and `HUBBUB_MASK_SH_LIST_STUTTER`.

## Integration Points
- Later headers such as DCN301, DCN31, DCN32, DCN35, and DCN42 reuse or extend this header's register/mask coverage.
- Implementations install the declared functions into `struct hubbub_funcs` so display core code can call generation-specific operations through the generic Hubbub interface.
- VM aperture and fault fields integrate with DCHUB system-context setup and VM fault diagnostics.

## Risks
- The register and mask lists must stay in lockstep with generated register tables; missing a field causes runtime register-helper access failures or incorrect bit operations.
- Watermark fields cover sets A-D uniformly, so a typo in one set can produce generation-specific underflow or pstate behavior that is hard to isolate.
- The AG aliases deliberately reuse DCN2.1 lists, which is safe only for variants whose register layout actually matches that subset.

## Test/Build Signals
- Build failures usually appear as missing fields in `struct dcn_hubbub_registers`, `struct dcn_hubbub_shift`, or `struct dcn_hubbub_mask` when macros are expanded.
- Runtime signals include DCC capability mismatches, watermark programming failures, VM fault reporting, and pstate/self-refresh regressions in AMD DC display paths.
