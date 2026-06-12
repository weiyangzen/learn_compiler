# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_opp.h

## Purpose
This header defines the DCN30 OPP register list macro by combining DCN10 OPP registers, DPG registers, and `FMT_422_CONTROL`.

## Important APIs/Data Structures
The only substantive API is `OPP_REG_LIST_DCN30(id)`. It expands to `OPP_REG_LIST_DCN10(id)`, `OPP_DPG_REG_LIST(id)`, and `SRI(FMT_422_CONTROL, FMT, id)`.

## Control Flow
There is no runtime flow. The macro is consumed by resource code when building DCN30 OPP register tables.

## Dependencies
It includes `dcn20/dcn20_opp.h`, which supplies base OPP/DPG macros and types. It also depends on `SRI` and FMT register symbols at expansion sites.

## Integration Points
DCN30 OPP resource construction can use this macro to create register descriptors compatible with inherited OPP programming helpers.

## Risks
The file contains no DCN30-specific structure or function declarations, so all behavior must come from inherited OPP code and resource glue outside this subset. If DCN30 needs additional OPP registers, this macro must be extended.

## Test/Build Signals
Successful resource table expansion is the build signal. Runtime validation should focus on OPP format programming, DPG behavior, and 4:2:2 control through inherited helpers.
