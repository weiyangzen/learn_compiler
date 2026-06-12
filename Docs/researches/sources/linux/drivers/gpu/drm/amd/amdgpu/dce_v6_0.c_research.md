# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/dce_v6_0.c

## Purpose

`dce_v6_0.c` implements AMDGPU display controller engine support for DCE 6.0/6.4 Southern Islands-era ASICs. It handles DRM KMS mode setup, CRTC and encoder creation, pageflip and vblank handling, HPD hotplug support, HDMI and DisplayPort audio packet programming, watermark/line-buffer programming, suspend/resume, and display soft reset.

The implementation is the DCE 6-specific bridge between AMDGPU display core code and hardware register layouts from the SI/DCE 6 generation. It supports Tahiti, Pitcairn, Verde, and Oland with resource counts adjusted per ASIC, and exports `dce_v6_0_ip_block` and `dce_v6_4_ip_block` for AMDGPU IP framework selection.

## Important APIs and Data Structures

- `dce_v6_0_ip_block` and `dce_v6_4_ip_block` are the exported IP block descriptors for DCE 6 major versions 6.0 and 6.4.
- `dce_v6_0_ip_funcs` supplies the AMDGPU IP lifecycle: early init, software init/fini, hardware init/fini, suspend/resume, idle, soft reset, and clock/power-gating stubs.
- `dce_v6_0_display_funcs` installs DCE 6 callbacks for bandwidth update, vblank counter reads, HPD operations, pageflip programming, scanout position, encoder creation, and connector creation.
- `dce_v6_0_crtc_funcs`, `dce_v6_0_crtc_helper_funcs`, and `dce_v6_0_drm_primary_plane_helper_funcs` define DRM CRTC and primary-plane behavior.
- `dce_v6_0_dig_helper_funcs`, `dce_v6_0_dac_helper_funcs`, and `dce_v6_0_ext_helper_funcs` define helper behavior for digital, DAC, and external encoders discovered from AtomBIOS.
- `dce6_wm_params` carries display watermark inputs: memory/engine/display clocks, DRAM channels, active/blank timing, viewport width, vertical scaler state, head count, bpp, line-buffer size, and scaler taps.
- `crtc_offsets`, `hpd_offsets`, `dig_offsets`, and `interrupt_status_offsets` map logical display resources to DCE 6 register blocks and interrupt status bits.
- Audio programming uses `struct amdgpu_afmt` and `struct amdgpu_audio_pin` instances stored in `adev->mode_info`, with endpoint read/write callbacks installed into `adev->reg.audio_endpt`.

## Control Flow

`dce_v6_0_early_init()` is the first major entry point. It installs audio endpoint register accessors, assigns display callbacks, computes CRTC count with `dce_v6_0_get_num_crtc()`, sets HPD/DIG counts by ASIC, and installs IRQ source functions. Tahiti/Pitcairn/Verde expose six CRTCs, six HPD pins, and six DIG blocks; Oland exposes two of each.

`dce_v6_0_sw_init()` registers legacy IRQ source IDs for CRTC vblank/vline, pageflip, and HPD events; configures DRM mode limits and properties; allocates CRTCs; asks AtomBIOS for connector and encoder topology; initializes AFMT and audio state; initializes vblank support; schedules pre-DCE11 hotplug work; and starts KMS polling. `dce_v6_0_sw_fini()` frees hardcoded EDID, stops polling, frees audio/AFMT state, cleans DRM mode config, and clears the mode-config initialized flag.

`dce_v6_0_hw_init()` disables VGA render, initializes DIG PHYs and display PLL via AtomBIOS helpers, initializes HPD pins, disables audio pins until mode setup, and enables pageflip IRQs. `dce_v6_0_hw_fini()` disables HPD, disables audio pins, releases pageflip IRQs, and flushes hotplug work. Suspend wraps common display suspend plus backlight-level save around hardware fini; resume restores the backlight register, performs hardware init, reapplies panel backlight level, and calls the common display resume helper.

CRTC mode setting follows the DRM helper path. `dce_v6_0_crtc_mode_fixup()` binds the encoder/connector to the CRTC, validates scaling, prepares the PLL, and selects a PPLL. DCE 6 uses PPLL0 directly for DP without an external DP clock, while non-DP monitors can share an existing non-DP PPLL or allocate PPLL2/PPLL1. `dce_v6_0_crtc_mode_set()` programs PLL and timing, programs scanout with `dce_v6_0_crtc_do_set_base()`, sets overscan/scaler state, resets the cursor, and stores the adjusted mode.

`dce_v6_0_crtc_do_set_base()` pins the framebuffer BO in VRAM, maps DRM formats to DCE 6 graphics depth/format fields, applies tiling flags, programs primary and secondary surface addresses, configures swap/crossbar behavior, bypasses the 8-bit LUT for 10-bit formats, sets pitch, viewport, desktop height, pageflip update mode, unpins the old framebuffer, and updates bandwidth/watermarks.

Watermarks are driven by `dce_v6_0_bandwidth_update()`. It first checks that mode config is initialized, updates display priority, counts active heads, and processes CRTCs in pairs because DCE 6 has three line buffers shared by CRTC pairs. `dce_v6_0_line_buffer_adjust()` chooses half or whole shared line-buffer allocation depending on the paired CRTC state, while `dce_v6_0_program_watermarks()` computes high/low latency watermarks and priority marks, writes DPG urgency controls, writes `PRIORITY_A_CNT`/`PRIORITY_B_CNT`, and stores line-time and vblank lead values on the CRTC.

Audio/AFMT setup supports both HDMI and DP paths. `dce_v6_0_afmt_init()` allocates AFMT objects for each DIG block. `dce_v6_0_encoder_prepare()` chooses a DIG encoder, assigns AFMT for DFP devices, handles I2C routers and eDP panel power, sets CRTC source, and programs formatter truncation/dithering. `dce_v6_0_encoder_mode_set()` enables AFMT for HDMI or DP modes and calls `dce_v6_0_afmt_setmode()`, which selects an audio pin, disables audio, mutes HDMI, writes speaker allocation/SAD/lipsync endpoint data, configures HDMI ACR/VBI or DP DTO, programs audio packets and AVI infoframe, unmutes and enables HDMI or DP secondary/audio packets, and then enables the endpoint audio pin.

Interrupt handling uses separate `amdgpu_irq_src_funcs` tables. CRTC IRQ state toggles vblank masks in `INT_MASK`; vline mask programming is a stub. Pageflip state toggles the graphics pflip interrupt mask. HPD state toggles HPD interrupt enable bits. Runtime CRTC IRQ processing acknowledges vblank or vline status, calls `drm_handle_vblank()` when enabled, and logs unexpected status. Pageflip IRQ processing clears the pflip status bit, completes pending flip state under `event_lock`, sends the vblank event, drops the vblank reference, and schedules unpin work. HPD IRQ processing acknowledges the pin and schedules delayed hotplug work.

## Dependencies

The file depends on AMDGPU core types and services, DRM KMS helpers, AtomBIOS CRTC/encoder/connector routines, AMDGPU BO pinning and tiling metadata, IRQ registration, delayed work, KMS polling, vblank helpers, fixed-point math, EDID audio parsing, and HDMI infoframe packing.

Register and bitfield definitions come from Southern Islands and DCE 6 headers: `sid.h`, BIF 3.0, OSS 1.0, GFX/GCA, GMC 6.0, DCE 6.0, and SI enum headers. Register access uses AMDGPU MMIO macros (`RREG32`, `WREG32`, `WREG32_P`, `REG_SET_FIELD`) and audio endpoint access through the installed `adev->reg.audio_endpt` callbacks.

Power-management dependencies include current clock fields and DPM clock queries. Display topology depends on AtomBIOS object tables. Audio behavior depends on the global `amdgpu_audio` switch and connector EDID data.

## Integration Points

The exported IP block descriptors integrate DCE 6 into AMDGPU ASIC setup. The AMDGPU IP framework calls `dce_v6_0_ip_funcs` for lifecycle transitions, while common display code calls through `adev->mode_info.funcs` after `dce_v6_0_set_display_funcs()` installs the DCE 6 display function table.

DRM integration occurs through mode-config setup, CRTC allocation, CRTC/plane helper installation, encoder helper installation, vblank initialization, and KMS polling. AtomBIOS integration is central: connector discovery, PLL programming, DTD timing, CRTC source selection, scaler/overscan setup, encoder DPMS, DIG initialization, backlight, and eDP panel power all delegate to AtomBIOS helpers.

IRQ integration uses legacy interrupt client IDs: CRTC sources are `i + 1`, pageflip sources are even IDs from 8 through 18, and HPD uses source ID 42. Hotplug integrates with `adev->hotplug_work`, while pageflip completion integrates with the AMDGPU flip-work lifecycle and DRM vblank event delivery.

`dce_v6_0_disable_dce()` is an external early-disable helper. It disables VGA render and clears active CRTC master enables under update locks when AtomBIOS reports DCE engine information.

## Risks

The code has tight hardware coupling. Incorrect resource counts, offset arrays, or register bit definitions can break display bring-up on one ASIC while appearing correct on another. DCE 6 paired line-buffer allocation is especially sensitive because active displays sharing a pair receive half-line-buffer allocation; unsupported large paired modes could underflow or require smarter CRTC placement.

Watermark math uses fixed assumptions for latency, efficiency, data return bandwidth, and `bytes_per_pixel = 4`. It computes priority marks and can force priority always on when bandwidth checks fail. Bad clock inputs or DRAM channel reads can produce unstable display behavior; the latency path divides by available bandwidth and relies on nonzero values.

Scanout and cursor paths pin GEM objects into contiguous VRAM and manually unpin old objects. Error handling around pinning, unsupported formats, or old-framebuffer unpin can leak pins or leave stale scanout state if changed carelessly. The format and tiling mapping is encoded with DCE 6-specific enum values, so cross-generation reuse is risky.

The vline interrupt state function is empty even though vline types are exposed through `num_types`; callers expecting vline mask control would not get real hardware state changes. Audio depends on EDID parser success and an available connected audio pin. The DCE 6 audio path handles both HDMI and DP, so regressions can affect packet timing, mute behavior, DTO selection, or secondary packet enablement.

Soft reset uses CRTC HV counter movement to infer hangs and pulses the DC soft-reset bit. False detections can disrupt active displays, while missed detections can leave recovery incomplete. HPD behavior deliberately disables interrupts on eDP/LVDS to avoid known AUX and DPMS issues, which constrains hotplug semantics for those connector types.

## Test and Build Signals

Build signals include successful compilation against DCE 6/SI register headers and valid prototypes for DRM, AtomBIOS, AMDGPU display, BO, IRQ, and audio helpers. Linkage should provide `dce_v6_0_ip_block`, `dce_v6_4_ip_block`, and `dce_v6_0_disable_dce()`.

Runtime signals include successful `early_init()` resource counts for Tahiti/Pitcairn/Verde/Oland, connector discovery from AtomBIOS, CRTC creation, working mode sets on supported DRM framebuffer formats, vblank counter progression, pageflip event completion, HPD events scheduling hotplug work, HDMI and DP audio packet programming, and suspend/resume restoring displays and backlight. Failure signals include `-EINVAL` for unsupported ASICs or unsupported framebuffer formats, PPLL allocation errors, EDID audio parser errors, and "No connected audio pins found" diagnostics.
