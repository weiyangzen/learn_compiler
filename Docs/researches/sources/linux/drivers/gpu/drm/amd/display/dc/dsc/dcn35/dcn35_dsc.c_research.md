# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dsc/dcn35/dcn35_dsc.c

## Purpose
This file adapts the DCN20 DSC backend for DCN3.5 hardware. It mostly reuses DCN20 behavior while adding DCN35-specific enable handling, single-engine capability reporting from DSCCLK, and fine-grain clock-gating control.

## Important APIs/Data Structures
The main APIs are `dsc35_construct`, `dsc35_set_fgcg`, and `dsc35_get_single_enc_caps`. A local `dcn35_dsc_funcs` table points most operations to `dsc2_*` helpers and overrides enable and single-encoder capability callbacks.

## Control Flow
Construction initializes a `struct dcn20_dsc` with DCN35 shift/mask tables cast to the DCN20 base type. Enabling first clears DSCC memory power force/disable bits, then follows the DCN20 pattern of checking existing clock/forward state, enabling the DSC clock, and routing the DSC forward path to the requested OPP pipe. Capability reporting fills version, slice counts, color formats, color depths, block prediction, max slice width, and derives throughput as `max_dscclk_khz * 3 / 1000`.

## Dependencies
It depends on `dcn35_dsc.h`, `dcn20_dsc` shared code, and `reg_helper` register access macros.

## Integration Points
Resource construction code can create DCN35 DSC instances that satisfy the generic `display_stream_compressor` interface used by `dc_dsc.c`. Fine-grain clock gating can be controlled by higher-level power management through `dsc35_set_fgcg`.

## Risks
The cast-based reuse of DCN20 structs requires DCN35 field lists to remain layout-compatible. The enable path has a hardware workaround for memory power state after idle exit; removing or bypassing it can produce intermittent enable failures.

## Test/Build Signals
Build should catch missing `DSC_FGCG_REP_DIS` fields. Runtime validation should exercise idle-exit DSC enable, FGCg toggling, and modes that require capability-derived throughput rather than the older DCN20 fixed clock constants.
