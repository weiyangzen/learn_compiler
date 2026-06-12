# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/Makefile

## Purpose
- Defines the kbuild object lists for the AMD Display Core link sub-component.
- Groups link core, accessories, hardware sequencing support, and protocol implementation files into `AMD_DISPLAY_FILES` using the common `$(AMDDALPATH)` prefix.

## Important APIs/Data Structures
- `LINK` lists core link objects: detection, DPMS, factory, resource, and validation.
- `LINK_ACCESSORIES` lists `link_dp_trace.o` and `link_dp_cts.o`, which correspond to the DP trace and compliance-test files in this work item.
- `LINK_HWSS` lists hardware sequencing support for DIO, DPIA, HPO DP, fixed VS/PE retimer variants, and virtual links.
- `LINK_PROTOCOLS` lists HPD, DDC, DPCD, DPIA, DP training variants, PHY, capability, eDP panel control, panel replay, IRQ handler, and DPIA bandwidth objects.
- `AMD_DAL_LINK*` variables apply source-directory prefixes before appending to `AMD_DISPLAY_FILES`.

## Control Flow
- There is no runtime flow; kbuild evaluates the variable assignments and includes these objects in the AMD display build.
- The file's ordering groups accessories before HWSS and protocols, but final link behavior is primarily controlled by `AMD_DISPLAY_FILES` aggregation.

## Dependencies
- Depends on the parent AMD display Makefile defining `AMDDALPATH` and consuming `AMD_DISPLAY_FILES`.
- Assumes every listed `.o` has a matching source file and any required headers are reachable through the display build include paths.

## Integration Points
- Connects `link_dp_trace.c` and `link_dp_cts.c` into the build through the accessories section.
- Connects link protocols and HWSS helpers that the CTS file calls for DPCD access, link training, PHY pattern programming, DPMS, and resource updates.

## Risks
- Object list drift can silently omit a feature or produce unresolved symbols when a source file is renamed.
- Adding a new accessory/protocol helper without listing it here prevents it from being built into the display module.
- Because all objects feed a shared `AMD_DISPLAY_FILES` variable, duplicate names or wrong prefixes can affect broader display build composition.

## Test/Build Signals
- A successful AMD display build confirms object names and paths are valid.
- Link errors around DP trace, CTS, training, or HWSS helpers often point back to this Makefile's object aggregation.
