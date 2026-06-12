# Research: sources/linux/drivers/media/platform/marvell/mcam-core.h

## Purpose
This header defines the shared Marvell camera controller interface between platform-specific Cafe/MMP drivers and `mcam-core.c`. It also provides register I/O helpers and controller register definitions.

## Important APIs/Data Structures
- Buffer-mode availability macros are derived from selected videobuf2 backends.
- `enum mcam_state`, `enum mcam_buffer_mode`, and `enum mcam_chip_id` describe core state, memory mode, and platform type.
- `mcam_buffer_mode_supported()` validates mode availability against the kernel configuration.
- `mcam_frame_state` tracks frames, single-buffer events, and delivered buffers.
- `mcam_camera` is the central shared state object filled partly by platform code and partly by the core.
- Inline helpers `mcam_reg_write()`, `mcam_reg_read()`, `mcam_reg_write_mask()`, `mcam_reg_clear_bit()`, and `mcam_reg_set_bit()` wrap MMIO access.
- Exported core declarations are `mccic_register()`, `mccic_irq()`, `mccic_shutdown()`, `mccic_suspend()`, and `mccic_resume()`.

## Control Flow
The header has no standalone runtime flow, but it defines the platform-to-core protocol: platform drivers populate the public fields in `mcam_camera`, then call `mccic_register()`, route IRQ status into `mccic_irq()`, and call shutdown or PM helpers during lifecycle transitions.

## Dependencies
- Linux list, clock provider, and workqueue APIs.
- V4L2 common, controls, video-device, and vb2 V4L2 APIs.
- Compile-time dependency on at least one selected vb2 memory backend; otherwise the header emits an error.

## Integration Points
- Cafe and MMP drivers include this header for register definitions, state layout, callbacks, and exported core function declarations.
- Register definitions cover frame buffer BARs, MIPI CSI2 controls/DPHY, IRQ status/masks, image pitch/size/offset, pixel format control, power/clock control, and SG DMA descriptor registers.
- The `mcam_camera` public fields are the integration boundary for MMIO resources, platform callbacks, clocks, bus type, MIPI DPHY settings, and buffer mode.

## Risks
- Platform code must not touch the private region of `mcam_camera`, but this is enforced only by comments.
- Locking rules split state across `s_mutex` and `dev_lock`; misuse by platform code can race register access and streaming state.
- Buffer mode support is compile-time conditional, so platform-selected modes can become invalid under different configs.

## Test/Build Signals
- Header compile should fail if no vb2 backend is selected, which is intentional.
- Build both Cafe and MMP users to validate the shared struct layout and exported declarations.
- Runtime validation should exercise register helper users through both frame IRQ and platform power paths.
