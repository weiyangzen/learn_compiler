# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn302.h

## Purpose
`dmub_dcn302.h` declares the DCN302 DMUB register table while reusing the common DCN20 interface.

## Important APIs/Data Structures
The header declares `extern const struct dmub_srv_common_regs dmub_srv_dcn302_regs;`. It imports all relevant common types and function declarations from `dmub_dcn20.h`.

## Control Flow
There is no runtime control flow. The header exists so ASIC dispatch code can reference the DCN302 register table symbol.

## Dependencies
It depends on `dmub_dcn20.h`. That dependency provides `struct dmub_srv_common_regs` and the shared hardware function declarations.

## Integration Points
The declaration is fulfilled by `dmub_dcn302.c`. The Makefile includes `dmub_dcn302.o`, allowing the broader display build to link code that references this register table.

## Risks
No DCN302-specific function declarations exist, so the backend assumes common behavior is sufficient. Future divergence would require adding explicit function declarations and corresponding dispatch updates.

## Test/Build Signals
Compilation validates the inherited type. Link success validates that `dmub_srv_dcn302_regs` is defined and included in the DMUB object list.
