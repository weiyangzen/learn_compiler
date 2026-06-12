# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/cyan_skillfish_ppt.h

## Purpose
This header exposes the single Cyan Skillfish entry point used to install its PowerPlay callback table into an SMU context.

## Important APIs/Data Structures
- Include guard `__CYAN_SKILLFISH_PPT_H__`.
- Exported declaration: `cyan_skillfish_set_ppt_funcs(struct smu_context *smu)`.

## Control Flow
The header has no executable flow. Device setup calls the exported function implemented in `cyan_skillfish_ppt.c`; that function assigns `smu->ppt_funcs`, table mappings, APU status, firmware interface version, and message-control mappings.

## Dependencies
- Requires `struct smu_context` to be declared by included SMU headers in the caller.
- Paired directly with `cyan_skillfish_ppt.c`.

## Integration Points
- Included by the Cyan Skillfish implementation and likely by ASIC selection code outside this subset.
- The setter is the integration boundary between generic SMU device discovery and Cyan Skillfish-specific PM behavior.

## Risks
- Minimal header surface keeps coupling low, but any signature change requires updating all ASIC selection callers.
- The header does not include `amdgpu_smu.h`, so includers must provide the `smu_context` declaration themselves.

## Test/Build Signals
- Compile signal is successful inclusion by callers.
- Link signal is successful resolution of `cyan_skillfish_set_ppt_funcs` from the SMU11 object list.
