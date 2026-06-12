# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn42/dcn42_dio_link_encoder.h

## Purpose
This header defines DCN42 link encoder register field coverage and declares the constructor plus HPD helper functions for the DCN42 link encoder implementation.

## Important APIs/data structures
- `LINK_ENCODER_MASK_SH_LIST_DCN42(mask_sh)` lists fields for DIG backend enable/clock/mode, DP DPHY training and FEC, DP link framing, MST slot allocation, AUX controls, HPD controls/status/filtering, DIO clock gating, and HDCP/TMDS-related gates.
- `dcn42_link_encoder_construct()` is the public constructor for DCN42 link encoders.
- `dcn42_get_hpd_state()` and `dcn42_program_hpd_filter()` provide local HPD operations used by the function table in the `.c` file.

## Control flow
There is no runtime control flow in this header. The macro is expanded when building register shift and mask tables, while the declarations are consumed by object creation code and function table assignment.

## Dependencies
The header includes `dcn401/dcn401_dio_link_encoder.h`, so DCN42 builds on DCN401 link encoder definitions. The mask/shift list depends on the `LE_SF` macro and ASIC register field names being available in including translation units.

## Integration points
This file is the register-field contract between DCN42 link encoder code and the generated/register-specific hardware definitions. It also exposes the constructor used by resource creation code and the HPD helpers used through `struct link_encoder_funcs`.

## Risks
Because the macro contains a broad set of fields across DP, AUX, HPD, FEC, DIO clock gating, and TMDS/HDCP, omissions can compile only when a path is unused or fail late during feature enablement. Duplicate or stale fields can hide mismatches between DCN42 register layout and inherited DCN401/DCN35 behavior.

## Test/build signals
The key build signal is successful construction of DCN42 link encoder mask/shift tables. Runtime validation should cover HPD status/filtering, DP link training, FEC status, MST allocation, AUX transactions, HDMI/TMDS setup, and clock-gating behavior.
