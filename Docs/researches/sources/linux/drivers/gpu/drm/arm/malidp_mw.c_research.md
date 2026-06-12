# Research: sources/linux/drivers/gpu/drm/arm/malidp_mw.c

## Purpose
Implements the Mali-DP memory-write/writeback connector. It validates writeback jobs, tracks writeback connector state, initializes DRM writeback support, queues jobs, and calls hardware memory-write enable/disable hooks.

## Important APIs/Data Structures
- `struct malidp_mw_connector_state` extends connector state with DMA addresses, pitches, format ID, plane count, and RGB-to-YUV coefficient state.
- `malidp_mw_encoder_atomic_check()` validates writeback framebuffer size, modifier support, format ID, pitch alignment, and DMA addresses.
- `malidp_mw_connector_init()` creates a DRM writeback connector for hardware that has `enable_memwrite`.
- `malidp_mw_atomic_commit()` queues writeback jobs and programs/clears memory-write hardware.
- `rgb2yuv_coeffs_bt709_limited[]` supplies conversion coefficients for YUV writeback.

## Control Flow
Connector init gathers all formats whose format table layer mask includes `SE_MEMWRITE`, adds connector helpers, and initializes a writeback connector for the Mali-DP CRTC. During atomic check, no job is a no-op; active jobs must exactly match the CRTC mode size, use no framebuffer modifier, map to a memory-write format ID, and provide aligned pitches. Atomic commit queues the writeback job before enabling hardware memory write with captured addresses/pitches; without a job it disables memory write.

## Dependencies
- DRM atomic, writeback, connector, framebuffer, GEM DMA, and probe helpers.
- Mali-DP driver state and hardware format/pitch helpers from `malidp_drv.h` and `malidp_hw.h`.

## Integration Points
- Called from `malidp_init()` in the main driver and from `malidp_atomic_commit_tail()` during every atomic commit.
- Uses `drm_writeback_queue_job()` to connect hardware completion later reported by SE IRQ handling.
- Uses hardware variant `enable_memwrite()` and `disable_memwrite()` hooks.

## Risks
- Writeback only supports exact mode-size capture and rejects modifiers; userspace must not assume arbitrary scaling or AFBC writeback.
- `rgb2yuv_initialized` suppresses repeated coefficient programming, so state duplication must preserve it correctly.
- DMA addresses are taken from GEM DMA objects during atomic check and must remain valid for the queued job.

## Test/Build Signals
- Build requires DRM writeback support and Mali-DP memory-write hooks.
- Runtime signals include connector presence, supported writeback formats, accepted exact-size writeback commits, rejected modifier jobs, and writeback completion from SE IRQ.
