# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dsc/Makefile

## Purpose
This Makefile fragment adds Display Stream Compression source objects to the AMD display build. It conditionally includes floating-point DCN DSC implementations and always includes common DSC logic.

## Important APIs and Data Structures
- Build variables are `DSC_DCN20`, `DSC_DCN35`, `DSC_DCN401`, `DSC`, `AMD_DAL_DSC`, and `AMD_DISPLAY_FILES`.
- Conditional block `ifdef CONFIG_DRM_AMD_DC_FP` controls inclusion of DCN20, DCN35, and DCN401 hardware-specific DSC objects.
- Common objects are `dc_dsc.o`, `rc_calc.o`, and `rc_calc_dpi.o`.
- `$(addprefix $(AMDDALPATH)/dc/dsc/,...)` and subdirectory variants form paths appended to `AMD_DISPLAY_FILES`.

## Control Flow
- When `CONFIG_DRM_AMD_DC_FP` is enabled, the fragment appends DCN20, DCN35, and DCN401 DSC object paths to `AMD_DISPLAY_FILES`.
- After the conditional, it always builds the common DSC objects under `dc/dsc`.
- The parent AMD display build system consumes `AMD_DISPLAY_FILES` to compile and link the selected objects.

## Dependencies
- Depends on parent make variables `AMDDALPATH`, `AMD_DISPLAY_FILES`, and Kconfig symbol `CONFIG_DRM_AMD_DC_FP`.
- Object names correspond to source files under `dc/dsc/dcn20`, `dc/dsc/dcn35`, `dc/dsc/dcn401`, and common `dc/dsc`.
- The hardware-specific files likely depend on floating-point build support gated by `CONFIG_DRM_AMD_DC_FP`.

## Integration Points
- Included by the broader AMD display Makefile hierarchy to assemble DSC code into the driver.
- Adding a new DSC generation requires defining a generation object variable and appending prefixed paths in the appropriate conditional block.
- Common DSC calculation code is always available to the build regardless of the FP gate.

## Risks
- A missing object append silently excludes hardware DSC support for that generation even if source files exist.
- Placing a floating-point-dependent object outside the `CONFIG_DRM_AMD_DC_FP` block can break non-FP builds.
- Path variable mistakes affect the parent build rather than this fragment alone.

## Test and Build Signals
- Build with `CONFIG_DRM_AMD_DC_FP=y` should compile common DSC plus DCN20, DCN35, and DCN401 DSC objects.
- Build with the option disabled should compile only `dc_dsc.o`, `rc_calc.o`, and `rc_calc_dpi.o`.
- Link errors indicate missing object paths or symbol dependencies between common and generation-specific DSC code.
