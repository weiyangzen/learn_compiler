# Research: sources/linux/drivers/gpu/drm/sti/sti_hqvdp.c

## Purpose
`sti_hqvdp.c` implements the HQVDP video-processing overlay plane. It boots XP70 firmware, manages firmware command buffers, validates NV12 scaling requests, selects scaler coefficient LUTs, posts commands through mailbox registers, handles interlaced bottom fields on VTG callbacks, and synchronizes disable.

## Important APIs/Data Structures
Large command structures model firmware blocks: `sti_hqvdp_top`, `vc1re`, `fmd`, `csdi`, `hvsrc`, `iqi`, and status blocks, combined as `struct sti_hqvdp_cmd`. `struct sti_hqvdp` stores registers, clocks, reset, VTG notifier, command DMA memory, VTG state, and firmware/registration flags. Helpers include `sti_hqvdp_get_free_cmd()`, `sti_hqvdp_update_hvsrc()`, `sti_hqvdp_check_hw_scaling()`, and `sti_hqvdp_start_xp70()`.

## Control Flow
Probe maps registers, gets HQVDP and main pixel clocks, deasserts reset, resolves VTG, and registers as a component. Bind creates an NV12 overlay plane. Atomic check validates scaling limits, DMA GEM object, min/max sizes, boots XP70 firmware on first use, enables the main pixel clock, and registers the VTG callback. Atomic update skips unchanged state, chooses a free command buffer, fills progressive defaults, framebuffer addresses/pitches, viewport/output sizes, interlaced deinterlacing fields when needed, scaler LUTs for horizontal/vertical scale, and writes `HQVDP_MBX_NEXT_CMD`. VTG callback posts a derived bottom-field command when pending or disables on flushing state.

## Dependencies
The file depends on Linux firmware, DMA, clocks, resets, component, and MMIO APIs; DRM atomic/GEM DMA helpers; local LUT tables, compositor, plane, and VTG helpers.

## Integration Points
`sti_drv.c` registers this platform driver separately from the compositor. `sti_crtc_atomic_flush()` enables/disables the mixer layer and commits/disables the separate VID block for `STI_HQVDP_0`.

## Risks
Firmware `hqvdp-stih407.bin` is mandatory for operation. Command-buffer availability is limited to two entries and update can be skipped if both are busy. Error paths may leave clocks/VTG registered after partial failures. Scaling checks depend on clock rates and integer math.

## Test/Build Signals
Runtime signals include firmware request success, XP70 ready state in debugfs, valid `NEXT_CMD`/`CURRENT_CMD` addresses, no command starvation logs, correct bottom-field field/sec accounting, and synchronized disable after VTG event.
