# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.h

## Purpose
Declares the DCN36 register-initialization function used by the DMUB service. It allows DCN36 to reuse the DCN35 hardware implementation with DCN36 generated register metadata.

## Important APIs/Data Structures
Declares `void dmub_srv_dcn36_regs_init(struct dmub_srv *dmub, struct dc_context *ctx)`. The function fills a `struct dmub_srv_dcn35_regs` table through the included DCN35 header.

## Control Flow
No control flow exists in this header. It supports service dispatch by exposing a callback signature.

## Dependencies
Includes `dmub_dcn35.h`, which supplies the DCN35 register macros, structs, and operation declarations. It forward-declares `struct dmub_srv`; `struct dc_context` is used through the included type context.

## Integration Points
`dmub_srv.c` selects this initializer for `DMUB_ASIC_DCN36` while keeping the standard DCN35 operation callbacks for reset, boot, mailbox, GPINT, diagnostics, and detection.

## Risks
The small interface hides compatibility assumptions. If DCN36 needs operation differences beyond register metadata, this header and service dispatch would need expansion.

## Test/Build Signals
Build signals are declaration and generated-register compatibility. Runtime signals include DCN36 register table initialization before first register access and normal DMUB service behavior.
