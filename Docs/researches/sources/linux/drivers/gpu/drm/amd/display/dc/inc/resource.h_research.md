# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/resource.h

## Purpose
`resource.h` declares AMD DC resource pool, pipe topology, clock, stream, plane, link, and DML2 helper APIs. It is the central contract for mapping validated display state onto limited hardware resources.

## Important APIs/Data Structures
Important constants and macros include memory type multipliers, `MAX_MCACHES`, and pipe sync helpers. `resource_caps` records hardware counts for TG/OPP/DPP/video plane/audio/stream encoder/PLL/DWB/DDC/VMID/DSC/DIG/DPIA/HPO/3DLUT/RMCM. `resource_straps`, `dc_mcache_allocations`, and `resource_create_funcs` support construction. `pipe_type` classifies `FREE_PIPE`, `OTG_MASTER`, `OPP_HEAD`, and `DPP_PIPE`.

The API covers ASIC id parsing, resource pool construction/destruction, stream/resource mapping, scaling/test-pattern/info-frame building, clock source reference management, timing/vblank synchronization checks, surface attach/validation, pipe topology acquisition/removal/update, topology queries, free pipe search strategies, clock resource mapping, audio usage, BPP conversion, temporary DP link resources, sync reset helpers, transmitter-to-phy mapping, link HWSS lookup, H timing checks, secondary pipe acquisition, test-harness encoder updates, DSCL program data access, DML2 callback setup, DET calculation, HPO acquisition query, and temporary DIO link encoder lookup.

## Control Flow
Validation and commit flows create or copy a `dc_state`, map stream resources, attach plane resources, assign clocks/link resources, build scaling and info-frame parameters, update pipe topology for ODM/MPC slice counts, and later remove or release resources as streams/planes disappear. Helper queries navigate from any pipe to its OTG master, OPP head, primary DPP pipe, or slice indexes.

## Dependencies
It includes private core types, core status, ASIC ids, and SMU power-management types. Many prototypes depend on `dc_state`, `resource_pool`, `resource_context`, `pipe_ctx`, streams, planes, clock sources, and link resources from private DC headers.

## Integration Points
This header is the resource orchestration layer between validation, hardware sequencing, link encoder assignment, scaling/color setup, DML/DML2 calculations, and pipe topology logging.

## Risks
Pipe topology updates can leave `new_ctx` invalid on failure, as documented for slice-count updates. Free-pipe selection affects hardware transition cost and correctness. Resource count fields must match ASIC capabilities. Typos in exported function names such as `recource_find_*` are part of the current API and should not be changed casually.

## Test/Build Signals
Build signals include broad caller compatibility. Runtime signals include modeset validation success, multi-plane and ODM/MPC split correctness, clock/link resource assignment, no pipe topology leaks, correct synchronization behavior, and stable transitions when displays or planes are added/removed.
