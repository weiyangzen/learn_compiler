# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dce112/dce112_hwseq.c

## Purpose

This file adapts the DCE 11.0 hardware sequencer for DCE 11.2. It relies on the DCE 11.0 function table for most behavior and overrides display power gating so DCE 11.2 can use its register layout and PTE programming requirements.

## Important APIs and Data Structures

- `dce112_hw_sequencer_construct(struct dc *dc)` calls `dce110_hw_sequencer_construct(dc)` and replaces `dc->hwseq->funcs.enable_display_power_gating`.
- `dce112_enable_display_power_gating()` maps `PIPE_GATING_CONTROL_INIT`, `ENABLE`, and disable cases to BIOS `ASIC_PIPE_*` actions, calls `enable_disp_power_gating()`, restores `CRTC_MASTER_UPDATE_MODE`, and initializes PTE state when not enabling power gating.
- `dce112_init_pte()` programs `DVMM_PTE_REQ` fields for maximum PTE requests and HFLIP request chunk sizing.
- `struct dce112_hw_seq_reg_offsets` and `reg_offsets[]` describe CRTC register offsets for six DCE 11.2 controllers.
- `HW_REG_CRTC()` computes per-controller register addresses from the base register plus offset.

## Control Flow

Construction is a two-step inheritance pattern. The file first installs all base DCE 11.0 callbacks, then swaps only the private display power gating callback.

When power gating is requested, `dce112_enable_display_power_gating()` chooses a BIOS action from the requested gating control. It calls the BIOS display power gating command for all non-init requests and for init of controller 0, then writes `CRTC_MASTER_UPDATE_MODE` back to zero because the BIOS command table may leave it at a different mode. For disable or init cases, it calls `dce112_init_pte()` so DVMM PTE request behavior is restored before pipe use. It returns true only for `BP_RESULT_OK`.

## Dependencies

- Includes `dm_services.h`, `dc.h`, `core_types.h`, `dce112_hwseq.h`, and `dce110/dce110_hwseq.h`.
- Uses DCE 11.2 register definitions from `dce/dce_11_2_d.h` and `dce/dce_11_2_sh_mask.h`.
- Depends on BIOS `enable_disp_power_gating()` and DC register helpers such as `dm_read_reg()`, `dm_write_reg()`, `get_reg_field_value()`, and `set_reg_field_value()`.
- Depends on `struct dc`, `struct dc_context`, `struct dc_bios`, and `enum pipe_gating_control` supplied by DC core headers.

## Integration Points

- Resource construction for DCE 11.2 calls `dce112_hw_sequencer_construct()` to configure the DC object.
- The DCE 11.2 override plugs into `dc->hwseq->funcs.enable_display_power_gating`, which is invoked by base DCE 11.0 init, context apply, and front-end power-down paths.
- The file intentionally reuses DCE 11.0 sequencing because the comment states the DCE 11.2 registers used here match DCE 11 in offset and structure, except for the overridden handling.

## Risks

- Register offset table length and controller ID must remain aligned with DCE 11.2 pipe count. A controller ID outside the six-entry table would compute an invalid register address.
- The BIOS command table side effect on `CRTC_MASTER_UPDATE_MODE` is explicitly corrected. Removing or moving that write can break later update locking or CRTC programming.
- PTE programming only touches `DVMM_PTE_REQ`, unlike the DCE 11.0 version that also programs `UNP_DVMM_PTE_CONTROL`. That difference should remain intentional for DCE 11.2.
- The constructor inherits a large DCE 11.0 behavior surface. Any base function semantics changes also affect DCE 11.2 unless this file adds an override.

## Test and Build Signals

- Build coverage should include `dce112_hwseq.o` and catch missing DCE 11.2 register symbols or callback signature mismatches.
- Runtime smoke tests should cover DCE 11.2 init and mode set, especially pipe power-gating transitions and display wake after power gating.
- Useful debug signals are BIOS power-gating return values, CRTC master update behavior after BIOS calls, and failures around PTE request programming.
