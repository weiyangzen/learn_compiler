# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dce120/dce120_hwseq.c

## Purpose

This file adapts the base DCE 11.0 hardware sequencer for DCE 12.0. It disables display power gating for bringup, adds DCHUB frame-buffer aperture programming, exposes an xGMI enable check for DCE 12.1 clock management, and installs a DCE 12.0-specific constructor.

## Important APIs and Data Structures

- `dce120_hw_sequencer_construct(struct dc *dc)` calls the DCE 11.0 constructor and overrides `enable_display_power_gating`, `update_dchub`, and `clear_surface_dcc_and_tiling`.
- `dce120_enable_display_power_gating()` is currently a stub that ignores all arguments and returns false. The disabled `#if 0` block contains a fuller BIOS/register-based implementation.
- `dce120_update_dchub(struct dce_hwseq *hws, struct dchub_init_data *dh_data)` programs DCHUB FB and AGP registers according to framebuffer mode.
- `dce121_xgmi_enabled(struct dce_hwseq *hws)` reads `MC_VM_XGMI_LFB_CNTL.PF_MAX_REGION` and treats nonzero as xGMI enabled.
- `struct dce120_hw_seq_reg_offsets` and related CRTC offset logic are present only inside a disabled `#if 0` block.
- `struct dchub_init_data` drives DCHUB setup with `fb_mode`, ZFB physical and MC base addresses, ZFB size, and initialized/valid flags.

## Control Flow

Construction follows the same inheritance pattern as DCE 11.2. The file installs base DCE 11.0 behavior, replaces the private power gating callback with the DCE 12.0 stub, registers DCHUB update handling, and sets DCC/tiling reset to the DCE 10.0 helper.

`dce120_update_dchub()` switches on `dh_data->fb_mode`. For ZFB-only mode, it intentionally writes an inverted FB base/top aperture and programs AGP base, bottom, and top from ZFB information. For mixed ZFB/local mode, it leaves FB location alone and programs AGP registers. For local-only mode, it clears AGP base/top and sets AGP bottom to a default high value. After any recognized or default path, it marks DCHUB initialized and clears the info-valid flag.

`dce121_xgmi_enabled()` is a simple register read path. It uses the DCE hardware sequencer register macros to read `PF_MAX_REGION`; zero means xGMI is disabled, any nonzero value means enabled.

## Dependencies

- Includes DCE 11.0 and DCE 10.0 sequencer headers to reuse base construction and DCC/tiling reset behavior.
- Includes `dce/dce_hwseq.h`, DCE 12.0 offset and shift/mask headers, `soc15_hw_ip.h`, `vega10_ip_offset.h`, and `reg_helper.h`.
- Uses register helper macros `REG_UPDATE`, `REG_UPDATE_2`, and `REG_GET` through the local `CTX`, `REG`, and `FN` macros.
- Depends on `struct dce_hwseq`, `struct dchub_init_data`, and framebuffer mode enum values such as `FRAME_BUFFER_MODE_ZFB_ONLY`, `FRAME_BUFFER_MODE_MIXED_ZFB_AND_LOCAL`, and `FRAME_BUFFER_MODE_LOCAL_ONLY`.

## Integration Points

- DCE 12.0 resource construction calls `dce120_hw_sequencer_construct()`.
- `dc->hwss.update_dchub` is used by display core initialization paths that need to program DCHUB addressing before display memory access.
- `dce121_xgmi_enabled()` is referenced by DCE 12.0 clock manager code to adjust behavior when xGMI is active.
- The DCE 12.0 constructor reuses most DCE 11.0 stream, plane, audio, panel, and bandwidth behavior, so it remains coupled to base callback semantics.

## Risks

- `dce120_enable_display_power_gating()` always returning false means callers must tolerate disabled display power gating on this generation. Re-enabling the `#if 0` block would require careful validation of DCE 12 register names and BIOS behavior.
- DCHUB programming shifts addresses by 22 bits and computes top from `zfb_mc_base_addr + zfb_size_in_byte - 1`; invalid or overflowing inputs would produce incorrect aperture registers.
- The function sets `dchub_initialzied` with the existing misspelled field name and clears `dchub_info_valid`; callers may rely on this state transition.
- The constructor comment says DCE 11.2 registers match DCE 11, which appears copied and is not fully descriptive for DCE 12.0. Avoid treating that comment as complete hardware documentation.
- xGMI detection depends only on `PF_MAX_REGION`; if future hardware changes semantics, clock manager behavior could be wrong.

## Test and Build Signals

- Build coverage should include `dce120_hwseq.o`, DCE 12.0 register definitions, and linkage from DCE 12.0 resource and clock manager code.
- Runtime validation should cover DCHUB initialization in local-only, ZFB-only, and mixed modes when available.
- xGMI systems should verify that `dce121_xgmi_enabled()` produces the expected clock manager behavior.
- Display power-gating paths should be observed for callers that expect a true result; the current implementation deliberately returns false.
