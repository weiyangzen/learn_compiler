# Research: sources/linux/drivers/gpu/drm/vc4/vc4_hvs.c

## Purpose

This file manages the VC4 Hardware Video Scaler (HVS), the global compositor/scaler block that translates framebuffer planes into per-output FIFOs consumed by pixel valves and transposers. It owns HVS register debugfs, display-list memory allocation and installation, filter-kernel upload, gamma LUT programming, channel start/stop, underrun IRQ handling, generation-specific hardware initialization, COB/LBM/UPM memory managers, and HVS component bind/unbind.

## Important APIs/Data Structures

- `struct vc4_hvs` is allocated by `__vc4_hvs_alloc()` and stores register base, display-list pointer, DRM memory managers for dlist/LBM/UPM space, UPM refcounts/IDA for VC6, clocks, regset metadata, and a back-pointer to `struct vc4_dev`.
- Debug register arrays `vc4_hvs_regs[]`, `vc6_hvs_regs[]`, and `vc6_d_hvs_regs[]` describe generation-specific debugfs dumps.
- Display-list allocation uses `hvs->dlist_mm` guarded by `hvs->mm_lock`; each CRTC atomic state receives a `vc4_state->mm` node sized by its active planes.
- `mitchell_netravali_1_3_1_3_kernel[]` is uploaded once into dlist memory for scaling filters.
- Public HVS/KMS entry points include `vc4_hvs_atomic_check()`, `vc4_hvs_atomic_begin()`, `vc4_hvs_atomic_enable()`, `vc4_hvs_atomic_disable()`, `vc4_hvs_atomic_flush()`, `vc4_hvs_stop_channel()`, `vc4_hvs_get_fifo_from_output()`, `vc4_hvs_get_fifo_frame_count()`, `vc4_hvs_mask_underrun()`, `vc4_hvs_unmask_underrun()`, `vc4_hvs_debugfs_init()`, and `vc4_hvs_dump_state()`.
- Generation-specific helpers include `vc4_hvs_init_channel()`, `vc6_hvs_init_channel()`, `vc4_hvs_hw_init()`, `vc6_hvs_hw_init()`, and `vc4_hvs_cob_init()`.

## Control Flow

- Platform probe registers a component. `vc4_hvs_bind()` maps registers, allocates the HVS object, selects debug regsets, obtains firmware and clocks for VC5/VC6, determines HDMI 2.0 and 4096x2160 capability from firmware max core clock, enables clocks, sets the display-list base pointer, initializes HVS hardware, uploads the filter kernel, configures COB partitions, and installs the underrun IRQ for pre-VC6 generations.
- `__vc4_hvs_alloc()` initializes display-list, LBM, and VC6 UPM memory managers. VC4/VC5 preserve the bootloader display-list prefix to avoid disturbing firmware scanout during takeover. VC6 reads CXM size when hardware access is available and uses plausible fixed sizes in KUnit tests.
- Atomic check sums the display-list word requirements of all planes on a CRTC, adds the end marker, and reserves a dlist block in `dlist_mm`.
- Atomic enable installs the dlist start pointer, updates current dlist/event bookkeeping, and initializes the selected HVS channel according to generation and mode. Disable stops the old assigned channel.
- Atomic flush writes plane display-list entries in z-order into the allocated HVS dlist block, appends `SCALER_CTL0_END`, updates background-fill bits, installs the dlist for active-to-active updates, updates vblank event bookkeeping, and applies gamma LUT changes on VC4/VC5.
- Underrun IRQ handling reads status/control, checks per-channel underrun bits that are actually unmasked, masks the offending underrun, increments `vc4->underrun`, logs an error, and clears per-channel interrupt flags.
- Unbind removes the persistent filter node, tears down all dlist/LBM nodes and managers, disables clocks, and clears `vc4->hvs`.

## Dependencies

- DRM atomic helper, vblank, debugfs, and device lifetime APIs are used throughout.
- Linux component, platform, clock, bitfield, and Raspberry Pi firmware APIs support bind-time setup.
- `vc4_drv.h` supplies `struct vc4_dev`, `struct vc4_hvs`, CRTC/plane state definitions, helper prototypes, and generation enums.
- `vc4_regs.h` supplies HVS register offsets and bitfields.
- `vc4_plane.c` provides `vc4_plane_dlist_size()` and `vc4_plane_write_dlist()`, which determine dlist allocation and contents.
- `vc4_crtc.c` calls the HVS atomic hooks and uses frame-count/channel helpers.

## Integration Points

- `vc4_kms.c` owns global HVS channel assignment and core-clock calculations, while this file executes the actual channel register programming and dlist writes.
- HDMI mode validation in `vc4_hdmi.c` depends on `hvs->vc5_hdmi_enable_hdmi_20` and `hvs->vc5_hdmi_enable_4096by2160`, which are set here from firmware max clock rate.
- Debugfs exposes `hvs_regs`, `hvs_dlists`, `hvs_underrun`, optional `hvs_upm`, and optional `hvs_load_tracker`.
- CRTC interrupt code uses `current_dlist`, `current_hvs_channel`, and frame-count helpers to coordinate page flips and events.
- Plane code allocates from HVS LBM/UPM managers and emits dlist words consumed by `vc4_hvs_atomic_flush()`.

## Risks

- Display-list memory management is shared global state. Leaking or double-removing `drm_mm_node`s can corrupt later commits.
- `vc4_hvs_atomic_flush()` must write exactly the number of dlist words reserved during atomic check; the code warns if the emitted count differs from `vc4_state->mm.size`.
- HVS channel start/stop and PV muxing are generation-specific. Using a VC4/VC5 path on VC6, or vice versa, can touch the wrong registers.
- Underrun interrupts are known not always to honor hardware masking, so the handler rechecks control bits. Changes here can produce interrupt storms or miss real underruns.
- Runtime register access uses `drm_dev_enter()` in most non-bind paths; interrupt and bind paths rely on device lifetime assumptions instead.
- The bootloader dlist reservation prevents visible takeover glitches. Changing `HVS_BOOTLOADER_DLIST_END` or dlist initialization can affect early console handoff.
- Firmware clock assumptions directly affect HDMI mode acceptance for VC5/VC6 systems.

## Test/Build Signals

- Build signal: this file requires HVS register definitions, CRTC/plane state structures, and plane dlist helpers to compile consistently.
- Probe signal: successful component bind, `hvs_regs` debugfs visibility, enabled core/disp clocks on VC5/VC6, uploaded Mitchell-Netravali filter, and configured COB partitions.
- Atomic signal: modesets should reserve dlist space, emit matching dlist size, install dlist pointers, and start/stop channels without warnings.
- Runtime signal: page flips should deliver vblank events, active dlist debugfs should decode entries, and underrun count should remain stable under normal display loads.
- KUnit signal: `__vc4_hvs_alloc()` has explicit test-friendly paths that avoid register reads for VC6 memory sizes.
