# Research: sources/linux/drivers/gpu/drm/lima/lima_bcast.c

## Purpose
This file implements Mali-450 broadcast-unit control for Lima's PP pipeline. The broadcast unit lets one PP command stream target several PP cores.

## Important APIs/Data Structures
Local MMIO helpers `bcast_write` and `bcast_read` access the broadcast registers. Public functions include `lima_bcast_enable`, lifecycle functions, `lima_bcast_mask_irq`, and `lima_bcast_reset`. The implementation uses `lima_ip.data.mask` to remember the set of present PP cores.

## Control Flow
Initialization scans `lima_ip_pp0` through `lima_ip_pp7`, records present cores in `ip->data.mask`, and writes the broadcast and interrupt masks. `lima_bcast_enable` builds a per-job mask for the first `num_pp` processors in the PP pipe and writes it while preserving high mask bits. Error handling can mask IRQs or reset the broadcast registers back to the initialized mask.

## Dependencies
It depends on `lima_device.h`, `lima_bcast.h`, `lima_regs.h`, Linux MMIO accessors, and the PP pipe topology built in `lima_device.c`.

## Integration Points
`lima_device.c` initializes this IP on Mali-450. `lima_pp.c` calls `lima_bcast_enable` for broadcast PP jobs and calls mask/reset helpers during task masking and error recovery.

## Risks
The mask assumes PP ids are contiguous from `lima_ip_pp0`. If pipe processor ordering changes, broadcast targeting can become wrong. Empty suspend/fini functions mean all persistent hardware cleanup is through reset/mask or device power control.

## Test/Build Signals
Build verifies register constants and prototypes. Runtime signals include Mali-450 multi-PP jobs using broadcast mode, correct interrupt routing, and successful recovery after PP task errors.
