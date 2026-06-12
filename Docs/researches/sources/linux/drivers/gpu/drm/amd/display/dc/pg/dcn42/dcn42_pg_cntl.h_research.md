# Research: sources/linux/drivers/gpu/drm/amd/display/dc/pg/dcn42/dcn42_pg_cntl.h

## Purpose
This header defines the DCN42 power-gating controller register/mask metadata and public PG control API.

## Important APIs/Data Structures
- `PG_CNTL_REG_LIST_DCN42()` enumerates PG config/status registers for domains 0-3, 16-19, 22-26, plus `DC_IP_REQUEST_CNTL`.
- `PG_CNTL_MASK_SH_LIST_DCN42(mask_sh)` maps domain force-on, power-gate, desired-state, FSM-status, and IP-request fields.
- `struct pg_cntl_shift`, `struct pg_cntl_mask`, `struct pg_cntl_registers`, and `struct dcn_pg_cntl` describe register metadata and wrap the base `pg_cntl`.
- Public prototypes expose DSC, HUBP/DPP, HPO, IO clock, plane/OTG, MPCC, OPP, OPTC, memory, DIO, init, create, and destroy operations.

## Control Flow
The header provides macro and type definitions only. Resource code expands the macros to build register metadata and calls `pg_cntl42_create()` to produce a `struct pg_cntl` with DCN42-specific function pointers.

## Dependencies
It includes `pg_cntl.h` for the base controller contract and resource enum definitions. The register-list macro requires `SR`; the field-list macro requires generated domain field constants.

## Integration Points
This header connects DCN42 resource construction to `dcn42_pg_cntl.c`. It exposes both `dcn42_pg_cntl_destroy()` and a generic `dcn_pg_cntl_destroy()` declaration, so callers must link against the intended implementation name.

## Risks
Domain 26 is DCN42-specific and must match source assumptions for DIO power gating. Register metadata and source switch statements must remain aligned. Declaring both destroy names can cause confusion if resource code expects one symbol while the object defines another.

## Test/Build Signals
Build signals include successful table construction for all domain 0-3/16-19/22-26 registers and fields. Runtime signals include valid status reads for DIO, memory, IO clock, HPO, DSC, HUBP/DPP, and plane/OTG domains.
