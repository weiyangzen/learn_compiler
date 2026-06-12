# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn303.h

## Purpose
`dmub_dcn303.h` declares the DCN303 DMUB register table and inherits the shared DCN20 DMUB interface.

## Important APIs/Data Structures
The only DCN303-specific declaration is `extern const struct dmub_srv_common_regs dmub_srv_dcn303_regs;`. The common register structure and function prototypes are included through `dmub_dcn20.h`.

## Control Flow
This header is declarative and has no runtime behavior. It provides the symbol contract for the DCN303 register table implementation.

## Dependencies
It depends directly on `dmub_dcn20.h`, which supplies the common register table type and baseline hardware function declarations.

## Integration Points
`dmub_dcn303.c` defines the table declared here. ASIC selection code can use the declaration to bind DCN303 hardware to the right offsets and fields.

## Risks
The lack of DCN303-specific function declarations means any behavior differences must be captured outside this header. If the implementation object is not built, references to `dmub_srv_dcn303_regs` will fail at link time.

## Test/Build Signals
Compilation validates inherited types. Link success validates that `dmub_dcn303.o` is included and exports the declared register table.
