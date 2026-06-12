# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn401/dcn401_hubp.h

## Purpose
This header defines the DCN 4.01 HUBP register/mask surface and declares the DCN401 public HUBP APIs. It adds 3DLUT fetch/load registers, DML2 setup entry points, MALL prefetch fields, mcache id/split-coordinate fields, and a DCN4-tailored field list.

## Important APIs/Data Structures
`HUBP_3DLUT_FL_REG_LIST_DCN401(inst)` lists 3DLUT FL config, bias/scale, address, control, and DLG parameter registers. `HUBP_MASK_SH_LIST_DCN401(mask_sh)` enumerates the full DCN401 HUBP field surface, including base HUBP control, surface addresses, DLG/TTU timing, cursor/DMData, flip/vblank timing, MALL/VMPG/UCLK fields, 3DLUT fields, mcache fields, read line, and segment allocation status. Function declarations cover setup, interdependent setup, flip/address programming, DCC, tiling, size, surface config, viewport, mcache, flip interrupt, blank check, cursor position, state readback, construction, 3DLUT operations, clear tiling, vready calculation, requestor programming, and deadline programming.

## Control Flow
The header contains no executable logic, but it defines the callable surface used by `dcn401_hubp.c` and later generation code. Function table construction in the source binds many of these declarations into `struct hubp_funcs`.

## Dependencies
It includes DCN20/DCN21/DCN30/DCN31/DCN32 HUBP headers and `dml2_0/dml21/inc/dml_top_dchub_registers.h`. It relies on DML2 register structs and DC color-management/plane/address types referenced by the prototypes.

## Integration Points
This header is used by DCN401 implementation and by DCN42, which reuses several DCN401 helpers. ASIC register tables consume the register and mask macros. DML2 display-mode programming calls the `hubp_setup2` and `hubp_setup_interdependent2` style APIs declared here.

## Risks
The DCN401 mask list intentionally differs from DCN3-era lists, omitting or changing some meta/DCC fields while adding new ones. Any mismatch against generated register headers can break register updates in subtle runtime ways. 3DLUT crossbar field names differ from DCN42, so reuse across generations must be explicit.

## Test/Build Signals
Successful compile of DCN401 and DCN42 consumers is the first signal. Runtime validation should cover DML2 setup, 3DLUT programming, MALL/mcache programming, cursor position, blank/flip interrupt behavior, and state readback consistency.
