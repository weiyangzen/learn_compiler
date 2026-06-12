# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_processpptables.h

## Purpose
This header exposes the Vega20 PPT processing callback table to the hwmgr backend. It keeps the implementation private while allowing `vega20_hwmgr_init()` to install the table parser/unparser hooks into `pp_hwmgr`.

## Important APIs/Data Structures
- `extern const struct pp_table_func vega20_pptable_funcs;` is the sole exported symbol.
- `struct pp_table_func` is defined outside this header and carries function pointers for PPT initialization and finalization.
- `struct pp_hwmgr` is included through `hwmgr.h` so the callback type contract is visible to consumers.

## Control Flow
There is no runtime flow in the header. At runtime, `vega20_hwmgr_init()` assigns the exported table to `hwmgr->pptable_func`; generic PowerPlay code later calls its `.pptable_init` and `.pptable_fini` entries.

## Dependencies
The header depends on `hwmgr.h` for `struct pp_table_func` and related PowerPlay manager types. The implementation behind the table depends on Vega20 VBIOS PowerPlay structures and AtomBIOS data-table access.

## Integration Points
This file is the integration bridge between the Vega20 backend and the common PPT lifecycle. It allows `vega20_hwmgr.c` to remain independent of the implementation details in `vega20_processpptables.c` while still installing the parser.

## Risks
- Any mismatch between the declared symbol and the implementation breaks backend initialization at link time.
- The header exposes no capability or version information; callers must rely on callback return codes during initialization.
- Since the PPT table must exist before SMU table upload, failure to install this callback leads to later hwmgr failures.

## Test/Build Signals
Build signals include successful linkage of `vega20_pptable_funcs`. Runtime signals include `hwmgr->pptable` being allocated and populated before `vega20_enable_dpm_tasks()` uses it.
