# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn30/dcn30_dccg.c

## Purpose

`dcn30_dccg.c` provides DCN3/DCN30 DCCG constructors. It reuses the DCN20 function behavior with DCN3 register tables supplied by the caller.

## Important APIs/Data Structures

- `dccg3_funcs` maps all DCCG operations to DCN20 helper implementations.
- `dccg3_create()` allocates and initializes a DCCG object with the DCN3 function table.
- `dccg30_create()` performs the same allocation and initialization for DCN30-specific construction call sites.
- Both constructors store `regs`, `dccg_shift`, and `dccg_mask` in `struct dcn_dccg`.

## Control Flow

Both constructors allocate zeroed `struct dcn_dccg`, handle allocation failure, assign the base context and shared `dccg3_funcs`, attach register metadata, and return the embedded base pointer. Runtime behavior then dispatches through reused DCN20 helper functions.

## Dependencies

The file includes `reg_helper.h`, `core_types.h`, and `dcn30_dccg.h`. Through the header it depends on DCN20 common DCCG structures and helper declarations.

## Integration Points

DCN3 and DCN30 resource construction paths use these constructors to bind generation-specific register lists from `dcn30_dccg.h` to common DCCG operations.

## Risks

- Reusing DCN20 operations assumes DCN3 register semantics remain compatible for all function-table entries.
- The two constructors are functionally duplicate; future changes must keep them synchronized.
- Allocation failure returns null and must be checked by resource construction.

## Test/Build Signals

Build signals include successful linkage against DCN20 helpers and resource construction references. Runtime signals include correct DCCG initialization, DPP DTO updates, and clock-gating behavior on DCN3/DCN30 ASICs.
