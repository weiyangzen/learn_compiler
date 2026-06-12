# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/dce_v8_0.c

## Purpose
Implements the AMDGPU DCE 8.x display controller IP block for CIK-era ASICs. It wires the IP lifecycle, DRM CRTC and encoder helpers, hotplug handling, page-flip and vblank IRQs, cursor and framebuffer programming, display watermark programming, HDMI/AFMT audio setup, and a public DCE-disable helper used when a virtual KMS path needs to quiesce legacy display hardware.

## Important APIs/Data Structures
- `dce_v8_0_ip_funcs` and exported `dce_v8_0_ip_block`, `dce_v8_1_ip_block`, `dce_v8_2_ip_block`, `dce_v8_3_ip_block`, `dce_v8_5_ip_block` publish the DCE lifecycle through `struct amd_ip_funcs` and `struct amdgpu_ip_block_version`.
- `dce_v8_0_display_funcs` fills `adev->mode_info.funcs` with display callbacks for bandwidth updates, vblank counters, HPD sensing, page flips, and encoder/connector creation.
- `dce_v8_0_crtc_funcs`, `dce_v8_0_crtc_helper_funcs`, and `dce_v8_0_drm_primary_plane_helper_funcs` expose CRTC cursor, gamma, mode-set, scanout, vblank, and panic-flush behavior to DRM.
- `dce_v8_0_crtc_irq_funcs`, `dce_v8_0_pageflip_irq_funcs`, and `dce_v8_0_hpd_irq_funcs` are the IRQ source function tables assigned to `adev->crtc_irq`, `adev->pageflip_irq`, and `adev->hpd_irq`.
- Static offset tables such as `crtc_offsets`, `hpd_offsets`, `dig_offsets`, `interrupt_status_offsets`, `pin_offsets`, and `vga_control_regs` map logical CRTC/HPD/DIG/audio indexes to DCE register offsets.
- `struct dce8_wm_params` is the local model for watermark calculations, carrying clock rates, mode timing, scale ratio, head count, bytes per pixel, line-buffer size, and memory channel count.

## Control Flow
Initialization enters through `dce_v8_0_early_init`, which installs audio endpoint register accessors, display callbacks, ASIC-specific CRTC/HPD/DIG counts, and IRQ callbacks. `dce_v8_0_sw_init` registers legacy IRQ source IDs, configures DRM mode limits and properties, allocates CRTCs, reads connector information from ATOM BIOS object tables, allocates AFMT blocks, initializes audio pins, initializes vblank tracking, and starts KMS polling. `dce_v8_0_hw_init` disables VGA rendering, initializes DIG PHYs and display PLLs through ATOM BIOS helpers, enables HPD handling, disables audio pins, and enables page-flip interrupts.

Modesetting flows through DRM helpers. `dce_v8_0_crtc_mode_fixup` binds the CRTC to an encoder/connector, validates scaling, prepares PLL data, and chooses a PPLL. `dce_v8_0_crtc_mode_set` programs PLL and timing through ATOM BIOS, calls `dce_v8_0_crtc_do_set_base` to pin and program the scanout BO and graphics registers, configures overscan/scaler, resets the cursor, and records the adjusted mode. Encoder preparation selects DIG/AFMT blocks, locks ATOM scratch registers, handles router/eDP power, sets the CRTC source, and programs FMT dithering/truncation; encoder mode-set additionally configures interlace and HDMI AFMT audio infoframes.

Runtime update paths are register-driven. Page flips update pitch and primary surface address registers, with the low address write triggering the flip. Cursor updates pin a cursor BO, program cursor address/position/size registers under cursor-update lock, and unpin the old cursor. HPD init walks DRM connectors, enables HPD pins, suppresses interrupt enablement for eDP/LVDS, acknowledges pending interrupts, sets polarity, and gets IRQ references.

Watermark updates count active heads, adjust each line buffer, build high- and low-clock `dce8_wm_params`, compute latency watermarks with fixed-point helpers, write A/B urgency watermarks, and save line-time and line-buffer lead values for DPM. IRQ processing acknowledges vblank/vline/pageflip/HPD status bits, forwards vblank events to DRM, completes page-flip work under `event_lock`, and schedules hotplug work.

Suspend calls the display suspend helper, saves the backlight register level, and tears hardware down. Resume restores backlight level, reinitializes hardware, refreshes panel backlight state, and calls the display resume helper. `dce_v8_0_soft_reset` samples CRTC HV counters to detect a hung display and toggles `SRBM_SOFT_RESET__SOFT_RESET_DC_MASK` when needed.

## Dependencies
- DRM core and helpers: EDID, fourcc formats, mode-config helper vtables, vblank handling, connector iteration, GEM objects, CRTC/encoder/plane helper callbacks, HDMI AVI infoframe helpers.
- AMDGPU core structures and helpers: `amdgpu_device`, `amdgpu_crtc`, `amdgpu_encoder`, `amdgpu_connector`, BO reserve/pin/unpin APIs, IRQ APIs, display helpers, KMS hotplug work, DPM clock queries, fixed-point math, and mode-info state.
- ATOM BIOS interfaces: CRTC enable/blank/PLL/timing/scaler/overscan/powergate helpers, encoder DPMS and mode fixup, connector discovery, backlight helpers, DIG info, LCD info, display engine PLL setup, scratch lock, and eDP panel power.
- Hardware register headers for DCE 8.0, GFX 7.2 enums, GMC 7.1, and OSS 2.0 provide register numbers, masks, shifts, and format constants.
- Module/global policy inputs include `amdgpu_audio`, `adev->asic_type`, `adev->flags`, `adev->pm`, `adev->cg_flags`, and `adev->clock`.

## Integration Points
- Exported IP block versions are selected by ASIC setup code and drive the normal AMDGPU IP lifecycle.
- `dce_v8_0_disable_dce()` is a non-static helper declared in `dce_v8_0.h`; it disables VGA render and any enabled CRTCs when firmware reports a DCE engine.
- The file owns `adev->mode_info.funcs` for DCE 8.x and populates `adev->mode_info.crtcs`, `adev->mode_info.afmt`, `adev->mode_info.audio`, and DRM `mode_config`.
- IRQ integration uses `amdgpu_irq_add_id`, `amdgpu_irq_get/put/update`, and source-specific `.set`/`.process` callbacks.
- Display enumeration depends on ATOM BIOS connector/encoder object tables, with `dce_v8_0_encoder_add` creating DRM encoders and assigning helper tables based on encoder object IDs and supported devices.
- Audio integration programs Azalia endpoint registers, HDMI/AFMT packets, SAD/speaker allocation data extracted from EDID, ACR values from `amdgpu_afmt_acr`, and selected audio pins tied to DIG encoders.

## Risks
- Register offset tables and ASIC-specific CRTC/DIG/HPD counts must stay aligned; out-of-range logical indexes can target incorrect display registers.
- `dce_v8_0_crtc_do_set_base` pins framebuffer BOs as contiguous VRAM and only unpins the old framebuffer on specific paths, so error handling around reserve/pin/unpin can leak pins or leave stale scanout state if changed carelessly.
- Watermark math uses fixed-point helpers and several hard-coded efficiencies, bytes-per-pixel assumptions, and latency constants; bad arithmetic can cause underflow, divide-by-zero, display under-run, or conservative performance loss.
- Audio programming assumes valid EDID-derived connector data and AFMT/pin state; missing connectors, no connected pins, or failed SAD parsing must remain non-fatal.
- IRQ processing relies on legacy source ID encodings and status-bit acknowledgement order. Changing mappings can break vblank accounting, page-flip completion, or hotplug scheduling.
- Several paths interact with ATOM BIOS side effects and scratch registers, so reordering encoder/CRTC preparation can affect PLL setup, panel power, and transmitter programming.

## Test/Build Signals
- Compile coverage comes from building `dce_v8_0.o` as part of the AMDGPU object list; register name or callback signature drift appears as C build errors.
- Runtime display signals include successful DRM mode-config initialization, connector enumeration output, vblank init for `num_crtc`, HPD interrupts, page-flip event completion, and absence of unsupported framebuffer format errors.
- Suspend/resume validation should show preserved backlight level, restored display output, and no leaked pageflip/HPD IRQ references.
- HDMI audio validation should check AFMT enablement, EDID SAD/speaker handling, AVI infoframe packing, and audio packet output on HDMI modes.
- Stress signals include modesets across supported ASIC types, cursor updates, async page flips, hotplug storms, DPMS transitions, panic flush behavior, and DPM clock changes that trigger bandwidth updates.
