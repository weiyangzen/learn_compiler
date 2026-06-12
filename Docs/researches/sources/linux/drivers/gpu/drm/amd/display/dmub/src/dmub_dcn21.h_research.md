# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn21.h

## Purpose
`dmub_dcn21.h` declares the DCN21 DMUB register table while inheriting the common DCN20 register structures and hardware function declarations.

## Important APIs/Data Structures
The only new API is `extern const struct dmub_srv_common_regs dmub_srv_dcn21_regs;`. The header imports `dmub_dcn20.h`, so consumers also see the common register table type and baseline function declarations.

## Control Flow
The header has no runtime control flow. Its role is to expose the DCN21 register table symbol to code that selects ASIC-specific DMUB register mappings.

## Dependencies
It depends directly on `dmub_dcn20.h`. That dependency is intentional: DCN21 shares the common register-table structure and function surface.

## Integration Points
ASIC selection code can include this header and bind DCN21 hardware to `dmub_srv_dcn21_regs` while using inherited function declarations. The corresponding implementation is `dmub_dcn21.c`.

## Risks
The header gives no distinct DCN21 function overrides, so any DCN21 behavioral divergence must be handled elsewhere. If the implementation object is omitted from the build, this extern symbol will fail at link time.

## Test/Build Signals
Compilation validates include ordering and the inherited type definition. Linking validates that `dmub_srv_dcn21_regs` is provided by `dmub_dcn21.c` and included through the DMUB Makefile object list.
