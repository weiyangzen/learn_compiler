# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn301/dcn301_dio_link_encoder.h

## Purpose
Defines DCN3.01 link encoder register and mask lists plus the constructor prototype. It specializes the DCN3 register set by adding `DP_DPHY_INTERNAL_CTRL` and exposing a DCN3.01 mask bundle.

## Important APIs/Data Structures
- `LE_DCN301_REG_LIST(id)` extends `LE_DCN3_REG_LIST(id)` with `DP_DPHY_INTERNAL_CTRL`.
- `LINK_ENCODER_MASK_SH_LIST_DCN301(mask_sh)` reuses DCN3.0 link encoder masks.
- `DPCS_DCN301_MASK_SH_LIST(mask_sh)` reuses DCN3 DPCS masks and adds `DPHY_FEC_EN`, `DPHY_FEC_READY_SHADOW`, `DPHY_FEC_ACTIVE_STATUS`, and AUX RX/TX timing fields.
- `dcn301_link_encoder_construct()` is the exported initializer.

## Control Flow
This header is declarative. Resource code expands its macros into register/field tables, then the C constructor binds those tables to runtime link encoder instances.

## Dependencies
It includes `dcn30/dcn30_dio_link_encoder.h`, making DCN3.01 a small layer over DCN3.0 declarations.

## Integration Points
The register macros integrate with ASIC resource initialization. The constructor prototype connects resource creation with the DCN3.01 C implementation.

## Risks
The reused DCN3 masks assume DCN3.01 register compatibility. If DCN3.01 hardware differs in FEC or AUX field layout, shared macros could compile but program the wrong bits.

## Test/Build Signals
Resource-table compilation validates field names. Runtime validation should include AUX communication, FEC enable/ready/active reporting, DP link training, and correct TMDS/DP output behavior.
