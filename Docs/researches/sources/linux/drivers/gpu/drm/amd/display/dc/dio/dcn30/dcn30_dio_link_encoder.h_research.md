# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn30/dcn30_dio_link_encoder.h

## Purpose
Defines the public DCN3.0 link encoder interface and register field lists. It extends the DCN2 link encoder register model with DCN3 DIG/DP/DPCS fields and exposes constructor, hardware-init, and stream validation entry points.

## Important APIs/Data Structures
- `LE_DCN3_REG_LIST(id)` enumerates DIG backend, TMDS, DP link, MSE, secondary packet, fast training, lane swap, and HBR2 pattern registers.
- `LINK_ENCODER_MASK_SH_LIST_DCN30(mask_sh)` extends DCN2 masks with TMDS DC balancer control.
- `DPCS_DCN3_MASK_SH_LIST(mask_sh)` extends DCN2 DPCS masks with data-order inversion, vboost, TX clock, and DP-alt fields.
- `dcn30_link_encoder_construct()`, `enc3_hw_init()`, and `dcn30_link_encoder_validate_output_with_stream()` form the callable interface.

## Control Flow
This header only declares compile-time tables and function prototypes. Including C files use the macros to generate per-instance register structures and then call the constructor to bind those structures into a runtime link encoder object.

## Dependencies
It includes `dcn20/dcn20_link_encoder.h` and therefore builds on the DCN2 link encoder structures, masks, and function declarations.

## Integration Points
The register-list macros are used by ASIC resource files when instantiating link encoders. Later DCN headers and C files include this file to reuse DCN3 base definitions while adding generation-specific behavior.

## Risks
The macro lists must match hardware register headers and the C code's field accesses. Any missing field can compile-break a register initializer or silently prevent a needed register update when reused by derived generations.

## Test/Build Signals
Compilation of resource tables is the primary build signal. Runtime smoke signals include correct AUX init, TMDS setup, DP link training, MST stream allocation, FEC state, and DP-alt state queries on DCN3-family hardware.
