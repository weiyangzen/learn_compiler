# Research: sources/linux/drivers/gpu/drm/amd/display/dc/pg/dcn35/dcn35_pg_cntl.h

## Purpose
This header defines DCN35 power-gating controller register/mask structures, domain register lists, and public PG control functions.

## Important APIs/Data Structures
- `PG_CNTL_REG_LIST_DCN35()` enumerates DCN35 PG config/status registers for domains 0-3, 16-19, 22-25, and `DC_IP_REQUEST_CNTL`.
- `PG_CNTL_MASK_SH_LIST_DCN35(mask_sh)` maps force-on, power-gate, desired-state, FSM-status, and IP-request fields.
- `struct pg_cntl_shift`, `struct pg_cntl_mask`, `struct pg_cntl_registers`, and `struct dcn_pg_cntl` bind register metadata to a `struct pg_cntl` base.
- Public prototypes expose per-domain PG controls, status initialization, creation, and destruction.

## Control Flow
This header has no executable flow. Resource code expands the register and field macros to build metadata tables, then creates a controller through `pg_cntl35_create()`. The source file uses the structures for register helper access.

## Dependencies
It includes `pg_cntl.h` for the base controller type, resource arrays, and function-table contract. The macros rely on `SR` and generated domain register/field constants.

## Integration Points
The header is the contract between DCN35 resource setup and `dcn35_pg_cntl.c`. It also exposes the generic `dcn_pg_cntl_destroy()` name used by callers expecting a base PG controller destructor.

## Risks
Domain register lists must match the hardcoded switch statements in the source file. The generic field list includes unused IPS fields in the structures, so initializers must remain consistent. Missing domain registers can make a PG control function compile or run incorrectly depending on macro expansion.

## Test/Build Signals
Compile signals include successful resource table initialization for all listed registers and fields. Runtime signals include valid `DOMAIN_PGFSM_PWR_STATUS` reads for DSC, HUBP/DPP, HPO, IO clock, memory, and plane/OTG domains.
