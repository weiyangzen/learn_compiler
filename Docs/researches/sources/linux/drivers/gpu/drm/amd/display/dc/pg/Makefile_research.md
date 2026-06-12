# Research: sources/linux/drivers/gpu/drm/amd/display/dc/pg/Makefile

## Purpose
This Makefile selects AMD Display Core power-gating controller objects for inclusion in the display driver build.

## Important APIs/Data Structures
- `PG_DCN35` lists `dcn35_pg_cntl.o`.
- `AMD_DAL_PG_DCN35` prefixes that object with `$(AMDDALPATH)/dc/pg/dcn35/`.
- `PG_DCN42` lists `dcn42_pg_cntl.o`.
- `AMD_DAL_PG_DCN42` prefixes that object with `$(AMDDALPATH)/dc/pg/dcn42/`.
- `AMD_DISPLAY_FILES += ...` appends the selected objects to the global display object list.

## Control Flow
The only build control is `ifdef CONFIG_DRM_AMD_DC_FP`. When floating-point DC support is enabled, DCN35 and DCN42 PG controller objects are appended to `AMD_DISPLAY_FILES`; otherwise this Makefile contributes no objects.

## Dependencies
The file depends on the parent build system defining `CONFIG_DRM_AMD_DC_FP`, `AMDDALPATH`, and `AMD_DISPLAY_FILES`. The listed object files correspond to source files under `dc/pg/dcn35` and `dc/pg/dcn42`.

## Integration Points
This Makefile integrates PG controller implementations into the AMDGPU display build. Resource code can only link against `pg_cntl35_create()` and `pg_cntl42_create()` when their objects are included by this build path.

## Risks
If `CONFIG_DRM_AMD_DC_FP` is not set, PG controller objects are omitted even though other code may reference their symbols under incompatible config guards. Path-prefix mistakes would produce missing object errors. Adding new PG variants requires both object-list and resource integration.

## Test/Build Signals
Build signals include `dcn35_pg_cntl.o` and `dcn42_pg_cntl.o` appearing in `AMD_DISPLAY_FILES` under `CONFIG_DRM_AMD_DC_FP`. Link failures for `pg_cntl35_create`, `pg_cntl42_create`, or destroy helpers indicate Makefile/config mismatches.
