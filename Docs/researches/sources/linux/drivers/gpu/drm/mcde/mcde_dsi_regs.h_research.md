# Research: sources/linux/drivers/gpu/drm/mcde/mcde_dsi_regs.h

## Purpose
This header defines the MCDE DSI controller register map and bitfield constants used by the DSI host and bridge implementation. It covers main link control, PHY control, command mode, direct commands, video mode timing, interrupt/status controls, clear registers, lane trim, and hardware ID.

## Important APIs and Data Structures
The file exports macros only. Major groups include `DSI_MCTL_*` for integration, data, PHY, PLL, timeout, enable, and status; `DSI_CMD_MODE_*` for command mode and TE errors; `DSI_DIRECT_CMD_*` for direct MIPI DSI packets and readback; `DSI_VID_*` for video packet/timing generation; status control/clear/flag registers; and `DSI_DPHY_LANES_TRIM`.

## Control Flow
There is no executable flow. `mcde_dsi.c` composes these offsets and masks into a sequence for command transfer, TE request, PHY startup, video timing setup, status polling, IRQ decoding, and shutdown.

## Dependencies
The header expects `BIT()` and integer types to be available through including C files. It is hardware-specific to the DSI block behind MCDE and is coupled directly to the register programming assumptions in `mcde_dsi.c`.

## Integration Points
All DSI register reads/writes in `mcde_dsi.c` use this header. The display IRQ path indirectly depends on these definitions because `mcde_dsi_irq()` decodes and clears DSI status bits before MCDE flow control reacts to TE events.

## Risks
Incorrect status/clear bit definitions can make interrupts sticky or hide real link errors. Timing fields with narrow masks can overflow if callers do not clamp values before shifting. Because much of the behavior is validated only on specific Ux500-era panels, unused or rare mode fields may be untested.

## Test and Build Signals
Compilation validates macro references. Hardware validation requires DSI host registration, successful panel command transfers, video-mode output without DSI error logs, TE/status interrupt clearing, and correct reset/startup behavior across disable/enable cycles.
