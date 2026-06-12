# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.h

## Purpose
Declares the DCN351 register-initialization callback for the DMUB service. It is the public interface for using DCN35-style operations with DCN351 generated register offsets.

## Important APIs/Data Structures
Declares `void dmub_srv_dcn351_regs_init(struct dmub_srv *dmub, struct dc_context *ctx)`. It relies on `struct dmub_srv`, `struct dc_context`, and DCN35 register structs provided through `dmub_dcn35.h`.

## Control Flow
No runtime control flow is present. The declared function is called by service setup before hardware register operations on DCN351.

## Dependencies
Includes `dmub_dcn35.h` and forward-declares `struct dmub_srv`. `struct dc_context` is used in the function signature via included DC headers.

## Integration Points
`dmub_srv.c` assigns this callback to `hw_funcs.init_reg_offsets` for `DMUB_ASIC_DCN351`. The resulting table is consumed by common DCN35 callbacks.

## Risks
The header assumes DCN351 remains compatible with the DCN35 register table shape. If new registers or fields are required, only changing the init callback may be insufficient.

## Test/Build Signals
Build catches missing declarations and signature mismatches. Runtime validation is correct register initialization and normal DMUB boot/command flow on DCN351 hardware.
