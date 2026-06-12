# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_dcn3.h

## Purpose
`dml2_pmo_dcn3.h` declares the DCN3 PMO policy callbacks for initialization, DCC/mcache optimization, Vmin optimization, and p-state support search.

## Important APIs/Data Structures
- Declares one initialization API and seven policy-stage APIs covering DCC/mcache, Vmin init/test/optimize, and p-state init/test/optimize.
- Each API accepts an in/out parameter bundle from `dml2_internal_shared_types.h`.

## Control Flow
No runtime control flow is present. The header defines the callback contract implemented by `dml2_pmo_dcn3.c`.

## Dependencies
It includes `dml2_internal_shared_types.h` for PMO instance and parameter bundle definitions.

## Integration Points
PMO factory code can assign these functions to a `dml2_pmo_instance`. Other architecture-specific PMO implementations can also reuse or wrap this policy surface.

## Risks
- Callback groups must be wired consistently; missing one stage changes optimization behavior.
- Adding a new policy stage requires changing this header, its implementation, and factory wiring together.

## Test/Build Signals
Build checks should ensure all declared functions are defined. Runtime tests should call each stage in the expected PMO optimization sequence and verify the in/out structures are updated.
