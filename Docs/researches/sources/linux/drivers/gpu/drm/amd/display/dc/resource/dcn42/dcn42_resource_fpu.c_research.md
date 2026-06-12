# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource_fpu.c

## Purpose
This file contains the DCN42 floating-point-protected z-state policy helper. It decides whether the current display state may allow Z8 residency and writes that decision back into the DML bandwidth context.

## Important APIs/Data Structures
- `dcn42_decide_zstate_support(struct dc *dc, struct dc_state *context)` is the only function in the file.
- It reads `dc->res_pool->pipe_count`, `context->res_ctx.pipe_ctx[]`, `context->streams[]`, stream signal type, PSR settings, Replay settings, and DML clock/stutter efficiency fields.
- It writes `context->bw_ctx.bw.dcn.clk.zstate_support`.

## Control Flow
The function starts with `DCN_ZSTATE_SUPPORT_DISALLOW`, asserts floating point is enabled, and counts active planes across pipe contexts. If there are no streams or no planes, it allows Z8 only. If there is exactly one eDP stream, it inspects the link for PSR version 1/PSR-SU 1 or Replay. PSR or Replay allows Z8 only; otherwise the function defers to the DML output `context->bw_ctx.bw.dcn.clk.zstate_support` and maps a true value to `ALLOW_Z8_ONLY`. DCN42 is explicitly documented as having no Z10 path.

## Dependencies
The file includes `dc.h` and `dcn42_resource_fpu.h`. It relies on DC core structures, link PSR/Replay fields, `dc_assert_fp_enabled()`, `DC_LOG_SMU`, and the `enum dcn_zstate_support_state` values defined elsewhere in DC.

## Integration Points
`dcn42_validate_bandwidth()` in `dcn42_resource.c` calls this helper after DML2 validation when the validate mode includes programming. The result feeds later power-management and clock programming decisions through the bandwidth context.

## Risks
The helper assumes `context->streams[0]->sink->link` is reachable for the single-eDP case; if stream or sink invariants change, null handling may need review. Policy is intentionally conservative and only allows Z8 in no-stream/no-plane or single-eDP scenarios, so multi-display power savings are not enabled here. Incorrect PSR/Replay fields can cause either missed residency or unsafe residency.

## Test/Build Signals
Build signals are successful compilation with FPU-protected DC resource code and no missing enum or logging symbols. Runtime signals include expected `zstate_support` values for blank state, plane-less state, single eDP with PSR, single eDP with Replay, single eDP without PSR/Replay using DML output, and non-eDP or multi-stream states.
