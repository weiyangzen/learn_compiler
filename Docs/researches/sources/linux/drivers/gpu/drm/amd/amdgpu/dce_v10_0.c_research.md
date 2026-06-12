# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/dce_v10_0.c

## Purpose

`dce_v10_0.c` implements the AMDGPU display controller engine support for DCE 10.0/10.1 ASICs, specifically the Fiji and Tonga paths selected in `dce_v10_0_early_init()`. It provides the DRM KMS display hooks, CRTC and encoder helper callbacks, hotplug detection, vblank/pageflip interrupt handling, HDMI audio/AFMT programming, display watermarks, suspend/resume handling, and soft-reset support for the display block.

The file is both a hardware register programming layer and a bridge between generic AMDGPU display services and DCE 10-specific register layouts. Its exported IP block descriptors, `dce_v10_0_ip_block` and `dce_v10_1_ip_block`, allow the AMDGPU IP framework to bind this implementation through the common `amd_ip_funcs` lifecycle.

## Important APIs and Data Structures

- `dce_v10_0_ip_block` and `dce_v10_1_ip_block` are the public IP block version descriptors for DCE major version 10, backed by the same `dce_v10_0_ip_funcs`.
- `dce_v10_0_ip_funcs` supplies `early_init`, `sw_init`, `hw_init`, `suspend`, `resume`, reset, and power/clock-gating callbacks to the AMDGPU IP framework.
- `dce_v10_0_display_funcs` fills `adev->mode_info.funcs` with display operations: bandwidth update, vblank counter, HPD sense/polarity/GPIO, page flip, scanout position, encoder creation, and connector creation.
- `dce_v10_0_crtc_funcs`, `dce_v10_0_crtc_helper_funcs`, and `dce_v10_0_drm_primary_plane_helper_funcs` attach DCE 10 behavior to DRM CRTC and primary-plane operations.
- `dce_v10_0_dig_helper_funcs`, `dce_v10_0_dac_helper_funcs`, and `dce_v10_0_ext_helper_funcs` attach encoder behavior for digital, DAC, and external encoder records discovered from AtomBIOS.
- `dce10_wm_params` is the working structure for display watermark math. It carries memory clock, engine clock, display clock, viewport, timing, scaler, line-buffer, bpp, head-count, and DRAM-channel values.
- Register offset tables (`crtc_offsets`, `hpd_offsets`, `dig_offsets`, and `interrupt_status_offsets`) map logical CRTCs, HPD pins, DIG/AFMT blocks, and interrupt status bits to DCE 10 register addresses.
- Golden register arrays (`golden_settings_tonga_a11`, `tonga_mgcg_cgcg_init`, `golden_settings_fiji_a10`, `fiji_mgcg_cgcg_init`) are programmed during hardware init for ASIC-specific display clock-gating and display block settings.

## Control Flow

Initialization starts in `dce_v10_0_early_init()`: it installs audio endpoint register callbacks, assigns display funcs, derives `num_crtc`, sets `num_hpd` and `num_dig` for Fiji/Tonga, and installs IRQ source functions. `dce_v10_0_sw_init()` then registers CRTC, pageflip, and HPD IRQ source IDs, configures DRM mode limits and properties, allocates CRTCs, reads connector/encoder topology from AtomBIOS, initializes AFMT/audio state, initializes vblank tracking, and starts hotplug polling.

Hardware initialization in `dce_v10_0_hw_init()` programs DCE 10 golden registers, disables VGA rendering, initializes DIG PHYs and the display engine PLL through AtomBIOS helpers, enables HPD handling, disables audio pins until a mode sets them up, and acquires pageflip IRQs for all CRTCs. Teardown in `dce_v10_0_hw_fini()` reverses HPD/audio/pageflip state and flushes delayed hotplug work.

Mode setting flows through DRM helper callbacks. `dce_v10_0_crtc_mode_fixup()` finds the encoder and connector for the CRTC, validates scaling, prepares the PLL, and chooses a PPLL. `dce_v10_0_crtc_mode_set()` programs the PLL and timing via AtomBIOS, sets the framebuffer base with `dce_v10_0_crtc_do_set_base()`, configures overscan/scaler state, resets the cursor, and stores the adjusted mode for power management. `dce_v10_0_crtc_dpms()` gates vblank state, CRTC enable/blank state, IRQ updates, gamma LUT loading, and power-management clock recomputation.

Scanout programming in `dce_v10_0_crtc_do_set_base()` reserves and pins the framebuffer BO into VRAM, converts DRM formats and tiling flags into `GRPH_CONTROL`/swap fields, writes primary and secondary surface addresses, configures viewport, pitch, LUT bypass for 10-bit formats, and triggers `dce_v10_0_bandwidth_update()` because bytes per pixel or active heads may have changed. Pageflips use `dce_v10_0_page_flip()` to program hsync/vsync update behavior, pitch, and the new primary surface address; the low-address write triggers the hardware update.

Watermark programming runs from `dce_v10_0_bandwidth_update()`: active heads are counted, each CRTC gets line-buffer allocation from `dce_v10_0_line_buffer_adjust()`, and `dce_v10_0_program_watermarks()` computes high- and low-clock latency watermarks from DPM or current clocks. The result is written through DPG watermark mask and urgency registers, with line-time and vblank lead values cached on the CRTC for DPM.

Audio and AFMT setup is tied to digital encoders. `dce_v10_0_afmt_init()` allocates one AFMT object per DIG block. `dce_v10_0_encoder_prepare()` chooses a DIG encoder, attaches the matching AFMT block for DFP devices, powers eDP panels when needed, selects I2C router ports, sets the CRTC source, and programs formatter dithering/truncation. `dce_v10_0_encoder_mode_set()` disables the encoder, restores interlace settings, and for HDMI enables AFMT and calls `dce_v10_0_afmt_setmode()`. AFMT mode setup selects an audio pin, disables audio while programming DTO, ACR, HDMI control, AVI/audio infoframes, SAD/speaker/lipsync endpoint data, packet controls, and then re-enables audio.

Interrupt control is divided by source. CRTC vblank/vline masks are controlled through `dce_v10_0_set_crtc_irq_state()`, pageflip masks through `dce_v10_0_set_pageflip_irq_state()`, and HPD masks through `dce_v10_0_set_hpd_irq_state()`. Runtime handlers acknowledge asserted hardware status bits, notify DRM vblank, complete pending pageflip work under `event_lock`, schedule BO unpin work, and schedule delayed hotplug work for HPD events.

Suspend calls the common display suspend helper, stores backlight level, then performs hardware fini. Resume restores the backlight register, performs hardware init, reapplies active backlight level, and calls the common display resume helper. Soft reset samples CRTC HV counters to detect a hung display block and pulses `SRBM_SOFT_RESET__SOFT_RESET_DC_MASK` if needed.

## Dependencies

This file depends heavily on AMDGPU core structures (`struct amdgpu_device`, `struct amdgpu_crtc`, `struct amdgpu_encoder`, `struct amdgpu_afmt`, `struct amdgpu_audio_pin`) and DRM/KMS structures (`drm_crtc`, `drm_encoder`, `drm_connector`, `drm_framebuffer`, `drm_plane`). It uses AtomBIOS helpers for CRTC timing, PLL setup, encoder DPMS, DIG init, connector discovery, backlight, scaling, and panel power.

Register definitions and bitfield helpers come from DCE 10, OSS 3.0, GMC 8.1, and interrupt source headers. Hardware access is through AMDGPU MMIO macros such as `RREG32`, `WREG32`, `REG_SET_FIELD`, and audio endpoint helpers through `adev->reg.audio_endpt`. It also depends on power-management clock queries (`amdgpu_dpm_get_mclk()`, `amdgpu_dpm_get_sclk()`), fixed-point math helpers (`fixed20_12`, `dfixed_*`), GEM/BO pinning APIs, DRM EDID audio parsers, HDMI infoframe packers, vblank helpers, KMS polling, IRQ registration, workqueues, and spinlocks.

## Integration Points

The main integration point is the AMDGPU IP block table via `dce_v10_0_ip_block` and `dce_v10_1_ip_block`. The IP framework calls this file during device bring-up, suspend/resume, reset, and shutdown. The second major integration point is `adev->mode_info.funcs`, which gives the wider AMDGPU display layer DCE 10-specific callbacks for encoder creation, pageflip programming, hotplug sensing, vblank counters, and bandwidth updates.

DRM integration happens when `dce_v10_0_sw_init()` sets mode-config callbacks, allocates CRTCs, installs CRTC helpers and plane helpers, initializes vblank, and creates encoders/connectors from AtomBIOS object tables. IRQ integration happens through `amdgpu_irq_add_id()` using legacy client source IDs for CRTC, pageflip, and HPD events. Audio integration is through AFMT objects attached to DIG encoders and audio endpoint read/write callbacks stored in `adev->reg.audio_endpt`.

The exported `dce_v10_0_disable_dce()` is an external utility for early display disable paths. It checks AtomBIOS DCE engine info, disables VGA render, and clears enabled CRTC master bits under update locks.

## Risks

This file performs direct hardware programming, so incorrect register offsets, bitfields, or write ordering can break modeset, pageflip completion, hotplug, audio, or suspend/resume. Several code paths assume `adev->mode_info.num_crtc`, `num_hpd`, and `num_dig` match the static offset arrays; adding a new ASIC without revisiting those arrays would be risky.

Framebuffer programming pins scanout and cursor BOs as contiguous VRAM and unpins old BOs after programming; error-path mismatches can leak pins or leave stale scanout state. Pageflip IRQ handling assumes pending flip state and `pflip_works` are coherent under `event_lock`; out-of-order interrupts are logged and ignored but still need careful event lifetime management.

Watermark calculations contain hard-coded efficiencies, latency assumptions, a fixed 4-byte-per-pixel assumption, and comments noting mode validation should handle priority decisions earlier. Bad calculations can lead to underflow, display corruption, or excess priority forcing. The latency watermark divides by available bandwidth, so clock/channel inputs must not produce zero.

Audio setup depends on connector EDID and a connected audio pin. Missing pins, missing connector lookup, or EDID parser failures degrade audio programming. DCE 10 only enables AFMT for HDMI in `encoder_mode_set()`, unlike older DP-aware paths, so DisplayPort audio behavior is intentionally limited by this implementation.

Soft reset uses HV counter sampling to infer display hangs. False positives or missed hangs affect reset recovery. HPD setup disables HPD interrupts for eDP/LVDS to avoid known AUX/power-management issues, which is deliberate but can affect hotplug semantics for those connector classes.

## Test and Build Signals

Build coverage should compile this file with the DCE 10 register headers and AMDGPU DRM support enabled. Important compile-time signals include valid definitions for all `mm*` registers, bitfield names, IRQ source IDs, and AtomBIOS/DRM helper prototypes.

Runtime signals include successful `dce_v10_0_early_init()` on Fiji/Tonga, successful `sw_init()` connector discovery, working DRM modeset, vblank counter progression, pageflip events delivered and BO unpin work scheduled, HPD interrupts scheduling `hotplug_work`, HDMI audio appearing with valid ELD/SAD programming, and suspend/resume restoring display and backlight. Negative-path signals include `-EINVAL` on unsupported ASICs, unsupported framebuffer format errors, no connected audio pin errors, and PPLL allocation failures for non-DP encoders.
