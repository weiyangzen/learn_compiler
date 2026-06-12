# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn35/dcn35_hubbub.c

## Purpose
This file implements DCN3.5 Hubbub behavior by reusing DCN32 helpers while adding DCN35 CRB sizing, Z8 stutter watermark programming, reference-clock bringup fallback, extended watermark readback, fine-grain clock gating, DCHVM initialization, and DCN35 constructor wiring.

## Important APIs/Data Structures
- `dcn35_init_crb` reads DET0-DET3 and COMPBUF current sizes, programs COMPBUF reserved spaces, and sets DET depth to `0x5FF`.
- `dcn35_program_compbuf_size` programs COMPBUF segments with 64 KB segment sizing and capacity assertions.
- `hubbub35_program_stutter_z8_watermarks` updates Z8 enter/exit watermarks for sets A-D, combining `safe_to_lower` gating with cached watermark comparisons.
- `hubbub35_get_dchub_ref_freq` reads global timer refdiv/enable and returns a 24 MHz or 12 MHz reference; if disabled, it enables the timer as a bringup fallback and asserts critical.
- `hubbub35_program_watermarks` composes DCN32 urgent/stutter/pstate/USR watermarks plus DCN35 Z8 watermarks, then programs arbiter saturation, outstanding thresholds, host VM QoS threshold, self-refresh, and USR force state.
- `hubbub35_wm_read_state` reads A-D watermark sets, including UCLK, FCLK, USR, and Z8 values.
- `dcn35_dchvm_init` initializes DCHVM/RIOMMU, disables gating during prefetch, waits for prefetch completion, and records `riommu_active`.
- `hubbub35_funcs` binds these callbacks.

## Control Flow
Construction directly initializes the `dcn20_hubbub` object and installs `hubbub35_funcs`. Initialization applies clock-gate debug policy, fine-grain clock gating, SDPIF control, outstanding request settings, and clears cached cstate/pstate watermarks. DCHVM initialization requests host VM init, polls RIOMMU active, performs prefetch with clocks and memory power held on, then re-enables dynamic gating.

## Dependencies
- Includes DCN30, DCN31, DCN32, and DCN35 Hubbub headers plus `dm_services.h` and `reg_helper.h`.
- Reuses DCN32 helper functions for most watermark classes, DET programming, watermark propagation, and USR force.
- Reuses DCN31 system-context initialization and DCN3 DCC compression capability.

## Integration Points
- Provides function-table callbacks for DCN35 resource construction.
- Host VM and RIOMMU setup integrate with GPU virtual memory display access.
- Fine-grain clock gating uses `dc->debug.enable_fine_grain_clock_gating.bits.dchubbub`.
- Watermark readback feeds diagnostics and debug tooling through `wm_read_state`.

## Risks
- The Z8 enter watermark A path does not consider `safe_to_lower` in its first comparison, unlike most other branches; this may be intentional but is a sensitive asymmetry.
- Reference-clock fallback writes hardware while asserting critical, indicating bringup-specific handling that should not mask production sequencing errors.
- DCHVM init relies on polling and register waits; failure to become active leaves `riommu_active` false without forcing the rest of the sequence.
- COMPBUF sizing asserts on invalid CRB layouts.

## Test/Build Signals
- Build signals include missing DCN35 HVM/QoS/clock fields or function-table member mismatches.
- Runtime signals include RIOMMU active/prefetch done, DCHUB refclk assertions, COMPBUF `CONFIG_ERROR`, Z8 watermark readback, fine-grain clock gating state, and self-refresh behavior.
