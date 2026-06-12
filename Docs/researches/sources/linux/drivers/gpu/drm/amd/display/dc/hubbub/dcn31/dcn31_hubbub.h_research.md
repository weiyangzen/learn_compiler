# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn31/dcn31_hubbub.h

## Purpose
This header declares DCN3.1 Hubbub register/mask coverage and public constructor/init functions. It extends DCN30-era fields with HVM, DET, COMPBUF, clock, SDPIF, memory power, and Z8 watermark registers.

## Important APIs/Data Structures
- `HUBBUB_REG_LIST_DCN31(id)` includes DCN30 registers plus DCHVM registers, DET0-DET3 controls, COMPBUF control, reserved COMPBUF space, debug control, clock control, SDPIF config, memory power mode, and Z8 stutter watermark registers.
- `HUBBUB_MASK_SH_LIST_DCN31(mask_sh)` maps fields for HVM/RIOMMU status, fractional urgent bandwidth, DET sizing/current state, COMPBUF size/current/config error, Z8 watermarks, VM fault state, clock gate controls, SDPIF port control, and DET memory power mode.
- Declares `hubbub31_init_dchub_sys_ctx`, `hubbub31_init`, and `hubbub31_construct`.

## Control Flow
There is no executable flow. The macros provide the register metadata needed by the DCN31 implementation, and the prototypes expose construction and initialization routines to the resource layer.

## Dependencies
- Includes `dcn21/dcn21_hubbub.h`, while its register list explicitly builds on `HUBBUB_REG_LIST_DCN30`.
- Depends on register symbol macros such as `SR` and field mapping macro `HUBBUB_SF`.

## Integration Points
- The header must align with `dcn31_hubbub.c`, especially DET/COMPBUF fields and Z8 watermark fields.
- DCHVM fields support host VM initialization through the function table's `dchvm_init` callback.
- SDPIF and clock fields support `hubbub31_init`.

## Risks
- Duplicate or missing register fields can break generated register table layout.
- Z8 fields are generation-specific; using this mask list on a variant without those fields would make watermark programming invalid.
- Register field names must match generated ASIC headers exactly.

## Test/Build Signals
- Compile errors during register table construction are the primary build signal.
- Runtime coverage should include CRB initialization, DET resizing, COMPBUF resizing, clock gating, SDPIF control, DCHVM init, and Z8 watermark programming.
