# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn301/dcn301_hubbub.h

## Purpose
This header specializes DCN3.0 Hubbub definitions for DCN3.01 by adding host-VM register coverage and declaring the DCN301 constructor.

## Important APIs/Data Structures
- `HUBBUB_REG_LIST_DCN301(id)` expands `HUBBUB_REG_LIST_DCN30(id)` and appends `HUBBUB_HVM_REG_LIST()`.
- `HUBBUB_MASK_SH_LIST_DCN301(mask_sh)` extends the DCN30 mask list with DCHVM fields for host VM init, GPUVMRET memory power request control, HVM clock gating, request clock modes, RIOMMU prefetch/power status, RIOMMU active status, and prefetch completion.
- `hubbub301_construct(...)` initializes a `struct dcn20_hubbub` with DCN301 register/shift/mask tables.

## Control Flow
There is no executable logic. Resource construction code expands the macros to populate register metadata and later calls `hubbub301_construct` to bind that metadata to the runtime Hubbub object.

## Dependencies
- Includes `dcn30/dcn30_hubbub.h`, inheriting DCN3 base fields and prototypes.
- Uses macro definitions from lower Hubbub headers, including `HUBBUB_HVM_REG_LIST` and `HUBBUB_SF`.

## Integration Points
- The HVM fields align with callbacks such as `hubbub21_init_dchub` or other DCHVM setup routines referenced by the DCN301 implementation.
- The header is consumed by DCN301 resource setup code that needs a generation-specific register list.

## Risks
- Host VM field coverage must exactly match the DCHVM hardware registers available on DCN301.
- Adding HVM fields without a matching register list can cause generated register table build errors or bad runtime register access.

## Test/Build Signals
- Compile-time macro expansion should reveal missing register symbols or shift/mask members.
- Functional signals include host VM initialization, RIOMMU active/prefetch completion, and display memory access under GPUVM conditions.
