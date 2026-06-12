# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/Makefile

## Purpose
This Makefile fragment enumerates DMUB service source objects for the AMD display driver build. It collects generic DMUB service objects plus per-DCN generation backend objects and appends their `$(AMDDALPATH)/dmub/src/` paths to `AMD_DISPLAY_FILES`.

## Important APIs/Data Structures
The important build variables are `DMUB`, `AMD_DAL_DMUB`, and `AMD_DISPLAY_FILES`. `DMUB` is the local object list, `AMD_DAL_DMUB` prefixes each object with the display source path, and `AMD_DISPLAY_FILES` receives the resulting file list for the larger display build system.

## Control Flow
Build flow is declarative. The file appends objects in groups: common service and register objects, DCN20 through DCN42 generation files, and then path-expands the list with `$(addprefix ...)`.

## Dependencies
The fragment depends on parent make infrastructure defining `AMDDALPATH` and consuming `AMD_DISPLAY_FILES`. The object names directly depend on matching `.c` files in this directory, including all DCN files listed in this work item.

## Integration Points
This is the build integration point for the DMUB backend code. If a DCN generation implementation is not listed here, its symbols will not be compiled into the AMD display driver object set even if headers declare it.

## Risks
The object list must stay synchronized with source files and ASIC support in the service initialization layer. Missing an object causes unresolved symbols or missing runtime dispatch support; keeping a stale object causes build failures when the source file is absent. The list is broad, so edits can affect many GPU generations.

## Test/Build Signals
The main signal is a successful AMD display driver build with all `dmub_*.o` objects resolved. Link failures point to missing objects or mismatched symbol declarations. A clean incremental build after touching one DCN source confirms this fragment still routes that object into `AMD_DISPLAY_FILES`.
