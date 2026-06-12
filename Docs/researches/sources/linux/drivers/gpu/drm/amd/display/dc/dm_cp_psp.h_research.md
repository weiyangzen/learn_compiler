# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dm_cp_psp.h

## Purpose
This header defines the Display Core interface to content-protection/PSP services used to enable ASSR and publish stream configuration data.

## Important APIs/data structures
- `struct cp_psp_stream_config` describes stream-to-hardware mapping: OTG, DIG backend/frontend, link encoder index, stream encoder index, DIO output, PHY, ASSR, MST, DP2, USB4, DM stream context, and DPMS state.
- `struct cp_psp_funcs` contains callbacks for `enable_assr()` and `update_stream_config()`.
- `struct cp_psp` stores an opaque service handle and callback table.

## Control flow
This header declares callback contracts only. Runtime control flows from Display Core into PSP/CPLIB through the callback table supplied by the platform layer.

## Dependencies
The header forward-declares `struct dc_link` and otherwise relies on standard integer and boolean types available through including contexts. It intentionally avoids pulling in full link definitions.

## Integration points
It is the boundary between display stream/link configuration and PSP-managed content-protection behavior. The stream config structure lets the PSP side correlate DC stream state with hardware encoder and PHY assignments.

## Risks
The config structure is compact and hardware-index heavy; stale or mismatched indices can enable ASSR or stream updates for the wrong path. The opaque `dm_stream_ctx` and `handle` require strict lifetime ownership outside this header.

## Test/build signals
Build signals are successful consumers that populate `struct cp_psp`. Runtime signals include ASSR enable success on supported links and correct PSP updates during stream enable, MST/DP2/USB4 changes, and DPMS transitions.
