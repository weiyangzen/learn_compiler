# Research: sources/linux/drivers/gpu/drm/tidss/tidss_irq.h

## Purpose
Defines the packed TIDSS/DISPC IRQ bit layout and declares IRQ management functions.

## Important APIs/Data Structures
Macros map VP events and plane underflows into a single `dispc_irq_t`: `DSS_IRQ_VP_FRAME_DONE`, `DSS_IRQ_VP_VSYNC_EVEN`, `DSS_IRQ_VP_VSYNC_ODD`, `DSS_IRQ_VP_SYNC_LOST`, and `DSS_IRQ_PLANE_FIFO_UNDERFLOW`. Inline helpers produce per-VP and per-plane masks.

## Control Flow
No runtime flow exists. DISPC code translates hardware raw IRQ registers to these packed bits, and IRQ code uses the masks to enable and dispatch events.

## Dependencies
Includes Linux types and `tidss_drv.h` for `dispc_irq_t` and max counts.

## Integration Points
Shared by DISPC IRQ translation and TIDSS IRQ dispatch. CRTC and plane code receive events derived from these masks.

## Risks
Bit layout must match `TIDSS_MAX_PORTS` and `TIDSS_MAX_PLANES`; changing those constants may shift plane bits. Hardware translation functions must use the same logical plane indexes.

## Test/Build Signals
Build catches macro syntax issues. Runtime signs are correct vblank/frame-done delivery per CRTC and correctly attributed plane underflow errors.
